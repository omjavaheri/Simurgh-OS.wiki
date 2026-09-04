# Construction et tests

🌐 [English](Building-and-Testing) · [فارسی](Building-and-Testing-fa) · **Français** · [العربية](Building-and-Testing-ar)

## Prérequis

- **Rust nightly épinglé** : `nightly-2025-01-15` (`rust-toolchain.toml` le
  sélectionne automatiquement via rustup). nightly est obligatoire pour
  `-Z build-std`.
- Composants : `rust-src`, `llvm-tools-preview`, `rustfmt`, `clippy`.
- QEMU (`qemu-system-{x86_64,aarch64,riscv64}`) pour exécuter n'importe
  quelle image.
- Firmware OVMF / AAVMF pour le chemin de démarrage UEFI x86_64/aarch64
  (les noms de paquets et la disposition des fichiers varient selon la
  distribution — voir la section sur le test de fumée QEMU ci-dessous).

## Builds sur l'hôte (crates indépendants de l'architecture uniquement)

Les `default-members` du workspace se limitent délibérément aux crates
indépendants de l'architecture (`hal-manifest`, `hal-core`, `hal-direct`,
plus les crates de couche 2 avec de la logique pure testable sur l'hôte, et
`ipc-protocol`), donc une commande simple à la racine du workspace n'essaie
**pas** de faire de la cross-compilation et **n'a pas besoin** de
`--target` :

```bash
cargo build            # construit l'ensemble default-members pour l'hôte
cargo test              # exécute leurs tests unitaires + d'intégration (matériel simulé)
cargo test -p hal-core                                    # un seul crate
cargo test -p hal-core interface_forwards_cpu_calls        # un seul test
```

Le `HardwareManifest` dynamique (basé sur `Vec`) de `hal-manifest` et ses
tests ne se compilent qu'avec la feature `alloc` :

```bash
cargo test -p hal-manifest --features alloc
```

Les crates `hal-<arch>` portent aussi des suites `#[cfg(test)]` sur l'hôte
pour leur logique pure (par exemple l'analyse CPUID) — leur assembleur de
démarrage et leurs points d'entrée d'architecture sont conditionnés par
`target_os = "none"`, donc `cargo test -p hal-x86_64` (etc.) fonctionne
directement sur l'hôte.

## Builds bare-metal cross-compilés

Les trois cibles d'architecture sont des **spécifications JSON
personnalisées** dans `targets/` (`x86_64-hal.json`, `aarch64-hal.json`,
`riscv64gc-hal.json`), pas des cibles rustup, et chaque cross-compilation a
besoin de `-Z build-std=core,alloc` (rustup ne fournit pas de copie
précompilée de `core`/`alloc` pour une cible personnalisée). **Préférez
toujours les alias `cargo x*`** définis dans `.cargo/config.toml` plutôt
que de taper à la main la commande brute `cargo build --target …` :

```bash
# Juste la HAL, par architecture
cargo xbuild-x86_64
cargo xbuild-aarch64
cargo xbuild-riscv64

# Le substitut de démarrage HAL pur (kernel-stub) — image complète et bootable
cargo xbuild-kernel-x86_64
cargo xbuild-kernel-aarch64
cargo xbuild-kernel-riscv64

# La véritable image du micro-noyau (Phase 2/3)
cargo xbuild-microkernel-x86_64
cargo xbuild-microkernel-aarch64
cargo xbuild-microkernel-riscv64
cargo xrun-microkernel-riscv64        # construit + démarre directement sous QEMU

# L'image ELF propre de chaque sous-système (doit être construite AVANT
# le véritable micro-noyau, qui les intègre via include_bytes!)
cargo xbuild-subsystem-device-manager-x86_64
cargo xbuild-subsystem-fs-native-x86_64
cargo xbuild-subsystem-driver-virtio-blk-x86_64
cargo xbuild-subsystem-driver-virtio-net-x86_64
cargo xbuild-subsystem-netstack-x86_64
cargo xbuild-subsystem-compositor-x86_64
cargo xbuild-subsystem-mm-service-x86_64
# ...mêmes noms avec le suffixe -aarch64 / -riscv64 pour les deux autres architectures
```

Chaque alias porte `-Z build-std=core,alloc -Z build-std-features=compiler-builtins-mem`
pour que l'image bare-metal n'ait besoin d'aucune libc externe pour
`memcpy`/`memset`/etc.

## Test de fumée QEMU

```bash
scripts/qemu-smoke.sh <x86_64|aarch64|riscv64>
```

Démarre l'image `kernel-stub` et vérifie que le journal série contient à
la fois `BootInfo validation: OK` et `Phase 1 complete`. riscv64 démarre
directement via SBI + `-kernel` ; x86_64/aarch64 construisent
`uefi-bootloader`, le déploient dans un ESP jetable, et démarrent via OVMF
(les variables d'environnement `OVMF_CODE=` / `OVMF_VARS=` remplacent les
chemins du firmware si le paquet `ovmf` de votre distribution ne
correspond pas aux valeurs par défaut du script — cela a déjà posé
problème au projet, certaines distributions ayant renommé `OVMF_CODE.fd`
en `OVMF_CODE_4M.fd`). `kernel-stub` s'installe dans une boucle d'arrêt et
ne se termine jamais, donc le script exécute QEMU sous `timeout` et
grep la sortie série capturée — un code de sortie `timeout` de 124 est
attendu, pas un échec.

C'est un script bash (maintenu en LF uniquement via `.gitattributes`) ;
exécutez-le sous Git Bash ou WSL sur Windows.

## Test d'isolation des fautes

```bash
scripts/qemu-fault-isolation-test.sh <x86_64|aarch64|riscv64>
```

Démarre la véritable image `kernel` et vérifie l'ensemble du cycle
plantage → détection → redémarrage : un processus pilote qui plante
délibérément est terminé sans affecter aucun autre processus, et
`device-manager` le redémarre de bout en bout via une véritable IPC
jusqu'à ce que sa politique de fenêtre de redémarrage se déclenche. C'est
exactement ce que la CI exécute à chaque push (riscv64 étant actuellement
marqué avec un `--allow-fail` documenté — voir [[Known-Issues-fr]]).

## Ce que la CI exécute réellement

`.github/workflows/ci.yml` exécute exactement les commandes ci-dessus —
build + test sur l'hôte, une matrice de cross-build par architecture (les
sous-systèmes sont construits avant le véritable micro-noyau, car
`kernel/kernel/build.rs` plante si un ELF de sous-système qu'il attend
d'intégrer n'est pas déjà construit), et les deux scripts QEMU pour les
trois architectures — à chaque push et pull request. Voir
[[Contributing-and-CI-fr]] pour la liste complète des workflows.
