# Wiki Simurgh-OS

🌐 [English](Home) · [فارسی](Home-fa) · **Français** · [العربية](Home-ar)

Simurgh-OS est un système d'exploitation basé sur les capacités, construit
depuis zéro pour trois architectures — **x86_64**, **ARM64/AArch64** et
**RISC-V (RV64GC)** — écrit en Rust (`no_std`), avec un minimum
d'assembleur spécifique à l'architecture, confiné à l'amorçage le plus
précoce.

Ce dépôt contient les **couches 1 à 3** du système : la couche
d'abstraction matérielle (HAL), le micro-noyau, et les sous-systèmes du
noyau qui s'exécutent comme des processus isolés en espace utilisateur
au-dessus. Les couches 4 et 5 (services système, compatibilité
POSIX/Linux, applications) vivent dans des dépôts séparés — voir
[Périmètre du dépôt](#périmètre-du-dépôt) ci-dessous.

## Pour commencer

| Page | Contenu |
|---|---|
| [[Architecture-fr]] | Les trois couches, le sens de dépendance des crates, le flux de démarrage |
| [[Crate-Reference-fr]] | Objectif en une ligne + statut de chaque crate du workspace |
| [[Building-and-Testing-fr]] | Configuration de la toolchain, chaque alias `cargo x*`, tests QEMU |
| [[Contributing-and-CI-fr]] | Le flux issue → branche → PR → CI → release, ce que fait chaque workflow GitHub Actions |
| [[Known-Issues-fr]] | Bugs ouverts et état actuel de l'investigation |

## État actuel

Le MVP de la couche 2 (les six critères d'acceptation : mécanisme mémoire,
IPC, dérivation de capacité + révocation inter-espace, un appel système
`Map` qui installe réellement des entrées de table de pages matérielles,
isolation U-mode/Ring-3/EL0, un ordonnanceur préemptif) ainsi que le
critère d'isolation des fautes de la couche 3 sont tous deux satisfaits sur
les trois architectures. La CI construit et teste au démarrage les trois
architectures à chaque push — voir le badge sur la page principale du
dépôt.

Sept processus de sous-système réels s'exécutent en tant qu'images ELF
construites séparément, lancés par le noyau et testés de bout en bout sur
de vrais démarrages QEMU : `device-manager`, `fs-native`,
`driver-virtio-blk`, `driver-virtio-net`, `netstack`, `compositor`, et
`mm-service`.

Un problème reste ouvert — voir [[Known-Issues-fr]] pour le détail.

## Périmètre du dépôt

**Dans le périmètre ici :** `hal/`, `kernel/`, `ipc-protocol/`,
`subsystems/`, `uefi-bootloader/`. Chaque crate de ce dépôt ne dépend que
d'autres crates de ce même dépôt — les dépendances vont strictement de bas
en haut (HAL → micro-noyau → sous-systèmes), jamais l'inverse.

**Hors périmètre (dépôts séparés) :** les services système, la
compatibilité POSIX, le gestionnaire de paquets, le courtier de sécurité,
la politique de profil, le SDK natif, l'environnement d'exécution de
compatibilité Linux, et les applications. Si vous cherchez l'un de ces
éléments, ce n'est pas le bon dépôt.

## Licence

MPL-2.0 — voir [`LICENSE`](https://github.com/omjavaheri/Simurgh-OS/blob/main/LICENSE)
dans le dépôt principal.
