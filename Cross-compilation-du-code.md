La BeagleBone Black étant une carte embarquée, elle dispose d'une puissance limitée. Lors de l'utilisation d'un langage compilé, il est donc beaucoup plus rapide de compiler le code depuis un ordinateur. 

## Installation d'un cross-compilateur sur votre PC

La BeagleBone Black utilise un processeur armV8 et fonctionne sous linux. Il nous faut donc trouver un compilateur dédié à cette architecture qui compile un code lut sous un linux. Nous avons choisit arm-linaro.

Installez la dernière version stable du compilateur sur votre PC.

_Procédure si vous êtes sous [windows](http://jkuhlm.bplaced.net/hellobone/) (on ne suivra pas les steps 6 et 7)_.

La procédure devrait fonctionner sous linux également.

## Compilation

En lieu et place d'une compilation dans un IDE, on utilisera un [makefile](http://perso.univ-lyon1.fr/jean-claude.iehl/Public/educ/Makefile.html)