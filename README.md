# Compilateur Jack et Snake

Projet collectif de L2 Informatique réalisé dans le cours de Système mono-tâche à l’Université d’Orléans, autour de l’architecture nand2tetris.

L’objectif est de passer d’un programme écrit en Jack à du code assembleur Hack. Le dépôt contient deux traducteurs écrits en Python et un jeu Snake écrit en Jack.

## Compilation

```text
Code Jack (.jack) → Code VM (.vm) → Assembleur Hack (.asm)
```

- `src/jack/` : compilateur Jack vers VM.
- `src/vm_translator/` : traducteur VM vers assembleur Hack.
- `examples/snake/` : code du jeu Snake.

Avec Python 3.10 ou plus récent, depuis la racine du dépôt :

```bash
mkdir -p build
cd build
python3 ../src/jack/Translator.py ../examples/snake
cp ../examples/snake/Sys.vm .
python3 ../src/vm_translator/Translator.py . Snake.asm
```

L’assembleur généré ne contient pas l’OS Jack.

## Snake

Le jeu peut être lancé avec le [VM Emulator de nand2tetris](https://www.nand2tetris.org/software) en chargeant le dossier `examples/snake/` avec l’OS intégré.

![Capture du jeu Snake](docs/images/snake-fin-partie.png)
