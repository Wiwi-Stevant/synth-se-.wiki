# en cour de redaction. revenez plus tard. une autres synthèse temporaire existe en attendant [synthese par IA (non sûr)](https://github.com/Wiwi-Stevant/synth-se-/wiki/Pipico)


# Schéma du Raspberry P Pico 2 : 
<img width="1291" height="802" alt="image" src="https://github.com/user-attachments/assets/b4159d74-1fcf-40e2-a929-f5b2b3abf64d" />

***

# Structure du code :
le code est divisé en plusieurs partie : 
* **les imports** -> on a besoin d'importer des fonctions qui ne sont pas directement intégré dans python (comme `machine`)
* `init()` -> ce qui doit être réalisé une seule fois au début.
* `main_loop()` -> la boucle principale qui est exécutée en permanance.
* **routines d'interruption** -> les fonctions qui seront appelées selon des conditions configurables. Par exemple :
  * à intervalle régulier dans le temps
  * lors de la reception d'une donnée sur un des modules de communication du microcontrôleur
  * lorsque l'état logique change sur une broche en entrée (par exemple si on appuie sur un bouton connecté à une broche)

***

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

### machine : 
comme dit plus tot, machine est la librairie qui set entre autres a initialiser les pins du pi pico
```py
from machine import Pin 
pin_x = Pin(1)          # pin_x désigne la pin 1 
pin_x.init(Pin.OUT)     # que l'on configure en sorie
```
ou, en utilisant uniquement le constructeur.
```py
from machine import Pin 
pin_x = Pin(1,Pin.OUT)  # pin_x désigne la pin 1 que l'on initialise en sortie
```

### Time : 
la differance entre sleep et Time viens du fait que utiliser `sleep(...)` met totalement le code ne pause tendit que `Time` lui laisse le code tourner ce qui nous permet d'executer du code même si nous attendons quelque chose. il est donc preferable d'utiliser time malgré sa complexité.
```

A compléter 

```

***

## Init() : 
### initialisé des Leds : 
La fonction `init()` vas nous permettre d'initialiser toutes les Pins importantes a utilisé comme les led, bouton ou autres.  
Il est possible que tout sois initialisé en global (donc dans aucune fonction).
```py
from machine import Pin

def init():
    Led = Pin(1,Pin.OUT)

init()
```
Dans cette exemple, on dit que l'on met une Led sur la Pin 1 (**attention** il faut regardé le numero qu'il y a apres le `GP`) ensuit on met le propriété `Pin.OUT` pour préciser que c'est une sortie. Nous mettrons presque tout le temps `Pin.OUT` sauf quand on voudra récupéré une valeur à l'intérieur du Pico.

Si nous voulons initialisé beaucoup de Led qui utilise des Pins voisines nous pouvons aussi faire comme cela : 
```py
from machine import Pin

def init():
    for i in range(4): 
        led = Pin(i)
        led.init(Pin.OUT)

init()
```
Explications : nous faisons une boucle de qui commence a 0 et qui finit a 3 (on indique le dernier nombre **non compris**). Ensuite on met la valeur de la boucle comme Pin utilisé et on finit par l'initialisé avec `init(Pin.OUT)`.

### Initialisé un bouton : 
```

A compléter 

```

### Changer la valeur d'une Pin : 
pour changer la valeur d'une Pin nous utilisons `.value(<la valeur>)`.
```py
from machine import Pin

def init():
    Led = Pin(1,Pin.OUT)
    Led.value(1)

init()
```
Ici nous initialisons la Led `Led` puis nous lui appliquons la valeur 1, donc on l'alume. Si on met 0 la Led s'étains.

#### Code intéressant : 
Voici un code qui permet d'afficher un nombre décimal en binaire grace a des Leds
```py
from machine import Pin

def init(): # on on initialise les led 
    for i in range(4): 
        led = Pin(i)
        led.init(Pin.OUT)

def set_leds(x): # on change la valeur des led
    for i in range(4): # pin 0 à 3
        led = Pin(i)
        led.value( (x>>i)%2 )

init()
set_leds(<le nombre a mettre en binaire>)
```
Tout d'abord on initie les Leds au Pins de 0 a 3 grace a `init()`. Ensuite on utilise `set_leds()` pour passer sur toutes les Pins de 0 a 3 et dans `led.value( (x>>i)%2 )` on convertit le nombre décimal placé dans `x` en binaire et on allume toute les Pins qu'il faut pour refaire le nombre en binaire.

***

## main_loop() : 
```

A compléter 

```

### Les boucle : 
contrairement en python classique, il est conseillé d'utiliser des boucle infini.  
d'ailleurs nous les écrivons comme cela `while 1 : ` au lieu de `while True : `  
*les deux methode fonctionne mais dans les exemples du cours, c'est plus la première version qui est utilisé.*
```

A compléter 

```

***

## routines d'interruption : 
```

A compléter 

```
***

# Autres truc IMPORTANT !!!
## ADC : 
sert a mesurer une valeur a l'entrer d'une pin (on peux utiliser un potentiometre et ainsi récupéré sa valeur)
* **TRES IMPORTANT** -> utiliser de l'ADC sur des pins pouvant servire a cela (regarder le schéma des pin pour voir les quels peuvent faire de l'ADC)  
```py
from machine import Pin, Timer, ADC
import utime

def timer_interrupt(timer1):
     TensionIn = ADC(0)
     lecture = TensionIn.read_u16()>>4
     tensionV = (lecture)*3.3/ (2**12)
     print("Tension : {:1.2f}V  ({:016b}, {:d})".format(tensionV,lecture,lecture))

def init_timer():
     timer1 = Timer()
     timer1.init(freq=2.0, mode=Timer.PERIODIC,callback=timer_interrupt)

def init():
     init_timer()

def main_loop():
     utime.sleep_ms(500) # rien d'utile ici pour le moment

init() 
while 1:
     main_loop()
```
### code potentielle qui pourrait y avoir sur base du code d'au dessus : 
```py
from io import * #on importe toutes les fonctions utile (machine, Timer, …)

def timer interrupt(timer1): #fonction qui est appelée toute seule part le truc en rouge 
    TensionIn = ADC(0) # on défini une variable sur la pin ADC0 (Pin spécial (GP26))
    lecture = TensionIn.read_u16() #on lit la valeur (tension) qu’il y a sur la pin ADC0
    tensionV = (lecture)*3.3/ 65535 #on transforme la valeur (u16) en équivalent voltes
    print("Tension : {:1.2f} V ({:016b}, {:d})".format(tensionV,lecture,lecture))
#Affiche : « Tension : la tension avec 2nbr après la virgule V (valeur ADC en 16 bits, valeur ADC en descimal) »

def init_timer(): #on crée une fonction init_timer
    timer1 = Timer() #on crée une variable en la transformant en timer 
    timer1.init(freq=2.0,  toutes les 2 seconde,
        mode=Timer.PERIODIC, callback=timer_interrupt)
#On le relance à chaque fois qu’il est fini, on appel la fonction timer truc

init_timer() #on appel la fonction qui crée le timer
while 1: #on fait une boucle infini
    pass #qui ne fait absolument RIEN
```
Résumé du code, toute les 2 seconde on affiche la tension qu’il y a sur le pin ADC(0) (GP(26))
Dans ce style là :
`Tension : 1.65 V (1000000000000000, 32768)`

***

## PWM (Pulse Width Modulation) : 
sert a généré des signaux a tres basse frequance pour par exemple géré la luminosité d'une led ou la vitesse d'un moteur.  pour les led la luminositer sera = a la moyenne entre les temps haut et bas du signal PWM.
* **TRES IMPORTANT** -> utiliser du PWM sur des pins pouvant servire a cela (regarder le schéma des pin pour voir les quels peuvent faire du PWM)  
<img width="1129" height="333" alt="image" src="https://github.com/user-attachments/assets/a412ae7e-2b19-4c2b-9937-9c5a248b890a" />

```py
from machine import Pin, PWM
import utime

def init():
     init_leds()
     init_button()
     pwm0 = PWM(Pin(0))      # création d'un objet PWM lié à la broche 0
     pwm0.freq(20)           # configuration de la fréquence

def main_loop():
     if get_button():
         duty_cycle = 10
     else:
         duty_cycle = 90

    pwm0 = PWM(Pin(0))
     pwm0.duty_u16( int(duty_cycle*65535/100) )    # duty cycle dans la plage 0-65535
     utime.sleep_ms(100)

init() 
while 1:
     main_loop()
```
* `duty_cycle` est exprimé en pourcentage
* 90 signifie :
  * le signal est actif 90 % du temps
  * donc la led sera tres lumineuse
***
## Dimmer (PWM + ADC) :
```py
def timer_interrupt(timer1):
    tension_in = ADC(0)
    duty_cycle = tension_in.read_u16()
    print(duty_cycle)
    pwm0 = PWM(Pin(0))
    pwm0.duty_u16( duty_cycle )

def init_timer():
    timer1 = Timer()
    timer1.init(freq=2,mode=Timer.PERIODIC,callback=timer_interrupt)

def init():
    init_leds()
    init_timer()
    pwm0 = PWM(Pin(0))
    pwm0.freq(1000)

def main_loop():
    utime.sleep_ms(100)

while 1:
    main_loop()
```
***

## Autres codes du cours : 

***

## potentielles Erreures : 
* Pin non définie, la pin pour la LED / Button n'est pas bien défini. (`Led = Pin(1,Pin.OUT)`)
* bloqué dans une boucle non voulue 
```py
# debut du code avec tt les truc

while fonction_quand_on_appuie_sur_le_bouton()
    while 1 :
        # du code
```
> la le probleme c'est que la boucle infinie dois être au dessus de la boucle de la fonction car la boucle de fonction ne vas jamais s'enclancher et si par miracle elle s'active on restera bloqué dans la boucle infini.
```py
# correction 

while 1 : 
    while fonction_quand_on_appuie_sur_le_bouton() :
        # du code
```
* probleme de frequance (le code s'execute trop vite ? pas de timer ? )
* fonction nn appeler (on créé une fonction mais elle n'est jamais appelé dans le code)
