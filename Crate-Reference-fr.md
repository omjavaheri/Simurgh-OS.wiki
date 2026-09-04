# Référence des crates

🌐 [English](Crate-Reference) · [فارسی](Crate-Reference-fa) · **Français** · [العربية](Crate-Reference-ar)

Objectif en une ligne pour chaque crate du workspace, regroupé par couche.
Voir [[Architecture-fr]] pour comment ils s'assemblent, et le commentaire
de documentation `src/lib.rs` de chaque crate pour le détail précis et à
jour — cette page est une carte, pas un substitut à la lecture du code.

## Couche 1 — HAL (`hal/`)

| Crate | Objectif |
|---|---|
| `hal-core` | Uniquement des contrats de traits indépendants de l'architecture (cpu, memory, timer, interrupt, compute, power, boot, error) — aucun code spécifique à une architecture. `PlatformHal<N>` agrège les six traits de capacité. |
| `hal-manifest` | La définition de référence unique pour la forme des régions mémoire / périphériques de calcul / domaines d'alimentation : un `HardwareManifestRaw` de taille fixe, `#[repr(C)]`, sans tas pour le démarrage précoce, plus un `HardwareManifest<Cap>` dynamique optionnel (avec la feature `alloc`) pour après l'existence du tas. |
| `hal-direct` | Accès avancé protégé par capacité (mapping MMIO, compteurs de performance, épinglage CPU, politique NUMA). Optionnel — doit rester non-liable dans une build verrouillée. La HAL ne fait ici que *vérifier* les jetons, jamais les émettre. |
| `hal-x86_64` | Implémentations de traits pour x86_64 + assembleur de démarrage intégré, `linker.ld`, et le premier point d'entrée Rust après `_start`. |
| `hal-arm64` | La même chose, pour ARM64/AArch64. |
| `hal-riscv64` | La même chose, pour RISC-V (RV64GC), démarrant via SBI + Device Tree plutôt qu'UEFI. |
| `uefi-bootloader` | Application UEFI (x86_64/aarch64) : charge l'image du noyau, récupère la carte mémoire du firmware + le RSDP ACPI, appelle `ExitBootServices`, saute vers `_start` avec le bloc de transfert. |
| `elf-loader` | Un analyseur étroit et ciblé pour exactement la forme d'ELF que ce workspace produit (64 bits, statique, `ET_EXEC`) — utilisé à la fois par `uefi-bootloader` (chargement de l'image du noyau) et `kernel-arch-glue` (chargement des images de processus des sous-systèmes). Délibérément pas une bibliothèque ELF généraliste. |

## Couche 2 — Micro-noyau (`kernel/`)

| Crate | Objectif |
|---|---|
| `kernel-cap` | Le modèle de capacité : `CapTable`, l'arbre de dérivation de capacités (CDT), et `revoke_cross_space` — invalider une capacité et toutes celles qui en dérivent, y compris celles accordées dans un autre espace de capacités. |
| `kernel-mm` | `UntypedMemory` / `retype`, et le mapping de l'espace d'adressage (application W^X). Uniquement le mécanisme mémoire — aucune politique. |
| `kernel-ipc` | Rendez-vous d'Endpoint, Notification, `SmallMessage`, `SharedRegion`, et le prédicat de chemin rapide qui décide quand un message peut contourner le chemin de dispatch général. |
| `kernel-sched` | L'ordonnanceur à deux modes (Interactif/Débit) : formule de poids en virgule fixe, comptabilité `ChainGroup`, et la boucle centrale de sélection/dispatch. |
| `kernel-core` | `KernelState`, construit à partir de `BootInfo` ; la machine à états de dispatch `SyscallOp` que traverse chaque appel système. |
| `kernel-arch-glue` | Le pont indépendant de l'architecture entre le `HalInterface` de `hal-core` et `kernel-core`. Construit le `KernelState` au démarrage, pilote la boucle d'ordonnancement, et fournit le chemin générique `spawn_process`/`spawn_process_from_elf` de lancement des sous-systèmes. |
| `kernel` | Le `[[bin]]` — la véritable image bootable du micro-noyau Phase 2/3. Lie exactement un crate `hal-<arch>`, sélectionné automatiquement via les dépendances `Cargo.toml` indexées par `target_arch`. |

## Contrat couche 2↔3

| Crate | Objectif |
|---|---|
| `ipc-protocol` | L'ensemble des messages que chaque sous-système de la couche 3 parle : les types de requête/réponse `fs`, `driver`, `display`, `net`, et `mm`, plus le `codec` écrit à la main qui les encode/décode en `SmallMessage` de `kernel_ipc`. `no_std`, versionné via une constante partagée `PROTOCOL_VERSION`. |

## Couche 3 — Sous-systèmes du noyau (`subsystems/`)

| Crate | Objectif |
|---|---|
| `root-task` | Le premier processus que le noyau démarre. Décide du plan de démarrage (quels services démarrent, dans quel ordre, avec quelles concessions de capacité initiales) — de la politique, pas un mécanisme. |
| `device-manager` | Supervise les processus pilotes : les démarre, détecte les plantages via IPC, et les redémarre sous une politique de budget de tentatives/backoff limité, sans perturber le reste du système. |
| `driver-framework` | Le trait `DeviceDriver` que chaque pilote concret implémente, plus la boucle `serve` qui décode les messages `ipc-protocol` en appels de trait. Lié dans chaque crate de pilote concret, ne s'exécute pas seul. |
| `driver-virtio-blk` | Un pilote de périphérique bloc virtio — le pilote MVP, isolé avec une capacité limitée à exactement une région MMIO et une ligne IRQ d'un périphérique. |
| `driver-virtio-net` | Un pilote de périphérique réseau virtio, via virtio-pci « modern » (x86_64/aarch64) ou virtio-mmio (riscv64). |
| `vfs-router` | La porte d'entrée du VFS : résout le chemin d'une `FsRequest` client par rapport à une table de montage via une correspondance de préfixe le plus long et la transmet au service de système de fichiers propriétaire de ce montage. |
| `fs-native` | Un backend de service de système de fichiers (`MemFs` en mémoire pour le MVP) — l'un des potentiellement plusieurs services vers lesquels un `vfs-router` peut router. |
| `netstack` | Le processus de pile réseau — un client IPC de `driver-virtio-net` plutôt qu'un serveur, le premier sous-système avec cette forme. |
| `compositor` | Le service d'affichage/composition — un serveur IPC, comme `fs-native`. |
| `mm-service` | Les décisions de politique mémoire que la couche 3 est autorisée à prendre : sélection de victime OOM, candidats à l'éviction de région swap (basé sur LRU), et équilibrage de charge des pools de calcul hétérogène. Il n'effectue jamais lui-même d'E/S — il demande au noyau d'agir, via un processus détenant les capacités pertinentes. |

## Substitut de démarrage

| Crate | Objectif |
|---|---|
| `kernel-stub` | Un substitut minimal de micro-noyau utilisé uniquement pour tester le transfert HAL pur en fumée (smoke-test) (affiche une bannière, valide `BootInfo`, s'arrête). Remplace le vrai binaire `kernel` dans `scripts/qemu-smoke.sh` — voir [[Building-and-Testing-fr]]. |
