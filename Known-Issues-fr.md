# Problèmes connus

🌐 [English](Known-Issues) · [فارسی](Known-Issues-fa) · **Français** · [العربية](Known-Issues-ar)

Le statut en direct appartient toujours à l'onglet
[Issues](https://github.com/omjavaheri/Simurgh-OS/issues) — cette page est
un instantané des issues ouvertes qui affectent le démarrage ou le bon
fonctionnement du système, conservée pour le contexte, pas comme
substitut au tracker.

## riscv64 : le processus `compositor` plante peu après sa première reprise

**Statut :** ouvert, investigué sur plusieurs sessions, pas encore corrigé.

Le processus du sous-système `compositor` plante uniquement sur riscv64 —
une faute de page d'instruction, pas une instruction illégale — peu après
sa première reprise (resume). x86_64 et aarch64 ne sont absolument pas
affectés ; la même image de processus et le même chemin de lancement
fonctionnent correctement là-bas.

Ce qui a été écarté grâce au débogage en direct (le gdbstub de QEMU +
`gdb-multiarch`, de véritables lectures de registres matériels, pas
seulement des impressions dans le journal série) :

- Le `UserContext` sauvegardé avec lequel le processus est repris est
  **correct** — son `sepc`/`satp` correspond exactement au vrai point
  d'entrée ELF du processus, confirmé à la fois dans les données du TCB
  sauvegardées et relu directement depuis le registre CSR du CPU
  lui-même juste après son écriture.
- Ni des données de reprise corrompues, ni un problème de taille de pile,
  ni un épuisement du tas (testé en multipliant par 8 le tas propre du
  processus, plantage identique).
- Se reproduit de manière identique sur deux builds/versions de QEMU
  indépendantes, ce qui écarte une particularité propre à un seul build.

Pistes actuelles : le registre `ra` dans la trame de trap sauvegardée
pointe dans `AtomicUsize::load`, et un autre registre contient un motif
binaire qui ressemble davantage à un « poison » de mémoire non initialisée
qu'à une valeur ou un pointeur plausible — ce qui restreint la recherche à
un endroit dans la séquence de changement de `satp` → `sret`, ou dans les
premiers cycles d'exécution immédiatement après, et à ce que fait à ce
moment le premier vrai chemin de traitement de requête du processus
(qui effectue justement un chargement atomique).

`scripts/qemu-fault-isolation-test.sh riscv64` s'exécute en CI avec un
`--allow-fail` documenté afin que cela reste visible à chaque push sans
bloquer le pipeline pour tout le monde.

---

Les problèmes historiques/de faible priorité qui ne bloquent pas le MVP
actuel (un plantage de Windows Hypervisor Platform sous un chemin
d'accélération spécifique, par exemple) sont suivis comme des issues
GitHub ordinaires, pas répétés ici.
