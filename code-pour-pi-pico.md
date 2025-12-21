# en cour de redaction. revenez plus tard. une autres synthèse temporaire existe en attendant [synthese par IA (non sûr)](https://github.com/Wiwi-Stevant/synth-se-/wiki/Pipico)

# structure du code :
le code est divisé en plusieurs partie : 
* `init()` -> ce qui doit être réalisé une seule fois au début.
* `main_loop()` -> la boucle principale qui est exécutée en permanance.
* **routines d'interruption** -> les fonctions qui seront appelées selon des conditions configurables. Par exemple :
  * à intervalle régulier dans le temps
  * lors de la reception d'une donnée sur un des modules de communication du microcontrôleur
  * lorsque l'état logique change sur une broche en entrée (par exemple si on appuie sur un bouton connecté à une broche)

## Time : 
la differance entre sleep et Time viens du fait que utiliser `sleep(...)` met totalement le code ne pause tendit que `Time` lui laisse le code tourner ce qui nous permet d'executer du code même si nous attendons quelque chose. il est donc preferable d'utiliser time malgré sa complexité.

# Les boucle : 
contrairement en python classique, il est conseillé d'utiliser des boucle infini.  
d'ailleurs nous les écrivons comme cela `while 1 : ` au lieu de `while True : `  
*les deux methode fonctionne mais dans les exemples du cours, c'est plus la première version qui est utilisé.*