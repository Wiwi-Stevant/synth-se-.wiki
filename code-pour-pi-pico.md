# en cour de redaction. revenez plus tard. une autres synthèse temporaire existe en attendant [synthese par IA (non sûr)](https://github.com/Wiwi-Stevant/synth-se-/wiki/Pipico)

# structure du code :
le code est divisé en plusieurs partie : 
* **les imports** -> on a besoin d'importer des fonctions qui ne sont pas directement intégré dans python (comme `machine`)
* `init()` -> ce qui doit être réalisé une seule fois au début.
* `main_loop()` -> la boucle principale qui est exécutée en permanance.
* **routines d'interruption** -> les fonctions qui seront appelées selon des conditions configurables. Par exemple :
  * à intervalle régulier dans le temps
  * lors de la reception d'une donnée sur un des modules de communication du microcontrôleur
  * lorsque l'état logique change sur une broche en entrée (par exemple si on appuie sur un bouton connecté à une broche)

## Les imports : 
Il y a des fonction qui ne sont pas forcement dans python que nous devons importer pour coder sur le Pi Pico.
* `machine` -> on l'utilise pour configurer les Pins du Pico
* `Time` (non obligatoire) -> on l'utilise pour faire des chronomètre qui est mieux comparé au `sleep()` qui pose plusieurs problèmes 

Pour faire ces imports nous devons faire comme ceci:
```py
from machine import Pin
from time import Time

...
```
Le import précise quel fonction importé du module. Si on veux tout importer il faut écrire `import *`.

## Init() : 
La fonction `init()` vas nous permettre d'initialiser toutes les Pins importantes a utilisé comme les led, bouton ou autres.  
Il est possible que tout sois initialisé en global (donc dans aucune fonction).
```py
from machine import Pin

def init():
    Led_Rouge = Pin(1,Pin.OUT)

...
```
Dans cette exemple, on dit que l'on met une Led rouge sur la Pin 1 (**attention** il faut regardé le numero qu'il y a apres le `GP`) ensuit on met le propriété `Pin.OUT` pour préciser que c'est une sortie. Nous mettrons presque tout le temps `Pin.OUT` sauf quand on voudra récupéré une valeur à l'intérieur du Pico.

Si nous voulons initialisé beaucoup de Led qui utilise des Pins voisines nous pouvons aussi faire comme cela : 
```py
# les imports
def init():
    for i in range(4): # pin 0 à 3
        led = Pin(i)
        led.init(Pin.OUT)

...
```

## Time : 
la differance entre sleep et Time viens du fait que utiliser `sleep(...)` met totalement le code ne pause tendit que `Time` lui laisse le code tourner ce qui nous permet d'executer du code même si nous attendons quelque chose. il est donc preferable d'utiliser time malgré sa complexité.

# Les boucle : 
contrairement en python classique, il est conseillé d'utiliser des boucle infini.  
d'ailleurs nous les écrivons comme cela `while 1 : ` au lieu de `while True : `  
*les deux methode fonctionne mais dans les exemples du cours, c'est plus la première version qui est utilisé.*