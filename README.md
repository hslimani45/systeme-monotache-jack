# Système mono-tâche – Compilateur Jack et Snake

Projet collectif de L2 Informatique réalisé à l’Université d’Orléans.

Le projet consiste à compiler du code Jack en instructions VM, puis à les traduire en assembleur Hack avec Python. Un jeu Snake écrit en Jack permet d'illustrer le fonctionnement de cette chaîne de compilation.

## Compilation

Avec Python 3.10 ou plus récent :

```sh
mkdir -p build
cd build
python3 ../src/jack/Translator.py ../examples/snake
cp ../examples/snake/Sys.vm .
python3 ../src/vm_translator/Translator.py . Snake.asm
```

## Snake

Pour jouer, charger les fichiers de `examples/snake/` dans le VM Emulator de nand2tetris avec l’OS Jack intégré. Les flèches permettent de diriger le serpent, Espace de passer au niveau suivant et Échap de quitter.

L’assembleur généré ne contient pas l’OS Jack.

![Capture du jeu](docs/images/snake-fin-partie.png)
