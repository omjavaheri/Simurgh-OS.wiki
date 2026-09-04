# Architecture

🌐 [English](Architecture) · [فارسی](Architecture-fa) · **Français** · [العربية](Architecture-ar)

Simurgh-OS est organisé en trois couches, chacune avec une dépendance
stricte et à sens unique envers la ou les couches inférieures. Un crate
d'une couche inférieure ne dépend jamais d'un type de crate d'une couche
supérieure — lorsqu'un *concept* de couche supérieure est inévitable (les
jetons de capacité, par exemple), le type devient un paramètre générique
plutôt qu'une dépendance directe.

```mermaid
graph TD
    subgraph "Couche 3 — Sous-systèmes du noyau"
        DM[device-manager]
        FS[fs-native]
        DRV[driver-virtio-blk / driver-virtio-net]
        NET[netstack]
        COMP[compositor]
        MM[mm-service]
        RT[root-task]
    end
    subgraph "Couche 2 — Micro-noyau"
        CAP[kernel-cap]
        MEM[kernel-mm]
        IPC[kernel-ipc]
        SCHED[kernel-sched]
        CORE[kernel-core]
        GLUE[kernel-arch-glue]
    end
    subgraph "Couche 1 — HAL"
        HCORE[hal-core]
        HMANIFEST[hal-manifest]
        HDIRECT[hal-direct]
        HX86[hal-x86_64]
        HARM[hal-arm64]
        HRISCV[hal-riscv64]
    end

    RT -.IPC/syscall.-> CORE
    DM -.IPC/syscall.-> CORE
    FS -.IPC/syscall.-> CORE
    NET -.IPC/syscall.-> CORE
    COMP -.IPC/syscall.-> CORE
    MM -.IPC/syscall.-> CORE
    CORE --> CAP
    CORE --> MEM
    CORE --> IPC
    CORE --> SCHED
    GLUE --> CORE
    GLUE --> HCORE
    HX86 --> HCORE
    HARM --> HCORE
    HRISCV --> HCORE
    HCORE --> HMANIFEST
```

## Couche 1 — Couche d'abstraction matérielle (`hal/`)

Le seul code de tout le système qui touche aux registres matériels, au
MMIO, ou aux instructions CPU privilégiées. Elle découvre le CPU, la
mémoire, les interruptions, les timers, le calcul hétérogène
(GPU/NPU/TPU/FPGA), et les informations d'alimentation/thermiques, produit
un `HardwareManifestRaw` de taille fixe, et transfère le contrôle au
micro-noyau via un appel de fonction Rust direct — pas d'appel système, pas
d'IPC, car le micro-noyau n'existe pas encore en tant qu'espace d'adressage
séparé à ce stade.

La découverte est toujours **complète**, quel que soit le profil
d'installation — décider *quoi faire* d'un périphérique découvert relève
d'une politique de couche 4, jamais quelque chose que la HAL conditionne
elle-même.

Chaque architecture (`hal-x86_64`, `hal-arm64`, `hal-riscv64`) implémente
le même ensemble de contrats de traits indépendants de l'architecture
définis dans `hal-core` (un module par responsabilité : cpu, memory,
timer, interrupt, compute, power, boot, error), plus son propre assembleur
de démarrage (`core::arch::global_asm!`) et son propre script de l'éditeur
de liens. `hal-direct` est un crate séparé, protégé par capacité, pour
l'accès avancé (mapping MMIO, compteurs de performance, épinglage CPU) qui
doit rester non-liable dans une build verrouillée.

## Couche 2 — Micro-noyau (`kernel/`)

Un binaire privilégié unique, délibérément étroit dans son périmètre : un
mécanisme *mémoire* (`UntypedMemory`/retype, pas une politique), un modèle
de capacité avec un arbre de dérivation de capacités (CDT) et une
révocation inter-espace, de l'IPC synchrone (Endpoint / Notification /
SharedRegion avec un prédicat de chemin rapide), et un ordonnanceur à deux
modes. Tout le reste — pilotes, systèmes de fichiers, réseau, « processus »
au sens traditionnel — appartient explicitement à la couche 3, pas à la
couche 2.

`kernel-arch-glue` est le pont indépendant de l'architecture : il consomme
une table de fonctions virtuelles écrite à la main en `#[repr(C)]`
(`hal_core::HalInterface`), construite une seule fois, de manière
générique, à l'intérieur de chaque crate `hal-<arch>`, de sorte qu'aucun
`#[cfg(target_arch)]` ni nom de type spécifique à une architecture n'a
jamais besoin d'apparaître au-dessus de la HAL.

## Couche 3 — Sous-systèmes du noyau (`subsystems/`, `ipc-protocol/`)

Chaque sous-système — `device-manager`, `fs-native`, `driver-virtio-blk`,
`driver-virtio-net`, `netstack`, `compositor`, `mm-service`, `root-task` —
est un vrai binaire ELF construit séparément, lancé par le noyau comme un
processus isolé en espace utilisateur, et ne parlant au noyau qu'à travers
la frontière syscall/IPC définie dans `ipc-protocol`. Aucun d'eux ne lie
directement `kernel-core`/`kernel-mm`.

`device-manager` supervise spécifiquement les processus pilotes : chaque
pilote s'exécute dans son propre processus avec un ensemble de capacités
limité à exactement un périphérique (sa région MMIO + sa ligne IRQ).
Lorsqu'un pilote plante, Device Manager le redémarre dans un *nouveau*
processus sans perturber le reste du système — le propre test d'acceptation
d'isolation des fautes du projet exerce ce cycle plantage → détection →
redémarrage de bout en bout sur de vrais démarrages QEMU.

## Flux de démarrage / transfert

1. Firmware → `uefi-bootloader` (x86_64/aarch64) **ou** directement SBI +
   Device Tree (riscv64).
2. `_start` (dans l'assembleur de démarrage de chaque crate `hal-<arch>`) :
   configure la pile, met `.bss` à zéro, appelle le point d'entrée Rust de
   cette architecture.
3. Le point d'entrée de l'architecture initialise le CPU, analyse la carte
   mémoire du firmware, initialise le timer et le contrôleur
   d'interruptions, exécute la découverte compute/power, assemble la
   structure HAL de haut niveau, et construit un `BootInfo` avec un nombre
   magique vérifié.
4. Il construit le `HalInterface` indépendant de l'architecture et appelle
   le point d'entrée du micro-noyau avec `(HalInterface, BootInfo)`.

## Manifeste : brut vs. dynamique

`HardwareManifestRaw` (`#[repr(C)]`, tableaux de taille fixe, sans tas) est
la seule forme du manifeste matériel qui existe pendant le démarrage
précoce, avant qu'aucun tas ne soit disponible. Une fois que la Root Task a
un tas, elle le convertit une seule fois en un `HardwareManifest`
dynamique, basé sur `Vec` ; les couches supérieures ne touchent plus jamais
la forme brute ensuite. La contrainte de taille fixe ne s'applique qu'au
point le plus bas du système, pas partout.

Voir [[Crate-Reference-fr]] pour ce que fait chaque crate individuel, et
[[Building-and-Testing-fr]] pour comment construire et démarrer tout cela
concrètement.
