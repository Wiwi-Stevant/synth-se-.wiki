# Raspberry Pi Pico 
## Disposition des pins :
<img width="1041" height="662" alt="image" src="https://github.com/user-attachments/assets/00d6278f-d89d-4296-82d2-0f621851a8e8" />

# Raspberry Pi Pico: Tutoriel de Prise en Main
## Résumé
Ce tutoriel fournit une introduction complète au Raspberry Pi Pico, détaillant son
matériel, les méthodes de programmation en MicroPython, la configuration des entrées/
sorties numériques et analogiques, la gestion du temps via délais et interruptions, l'envoi
de données, et l'implémentation de la Modulation à Largeur d'Impulsion (PWM) matérielle
et logicielle. Il couvre également l'utilisation des interruptions sur les broches pour une
gestion réactive des événements.
## Présentation du Matériel
* Le **Raspberry Pi Pico** est une carte à microcontrôleur conçue pour:
  * Accéder facilement aux broches du microcontrôleur **RP2040**.
  * Permettre la programmation directe via USB depuis un ordinateur.
  * Générer un signal d'horloge à quartz pour cadencer les instructions et compter le
temps précisément.
* **Microcontrôleur RP2040**:
  * Type **Cortex dual core**.
  * Architecture **RISC** (Reduced Instruction Set Computer), contrastant avec **CISC** (Complex Instruction Set Computer) comme les processeurs x86/x64.
  * Fait partie de la famille **ARM**, retrouvée dans smartphones, ordinateurs Apple
récents, et systèmes Linux (hors MS Windows nécessitant souvent x86).
* **Broches accessibles**: Visibles sur la carte, elles sont configurables comme entrée,
sortie, port de communication série, entrée analogique, etc.
## Programmation en MicroPython
* Le microcontrôleur est programmé en **Python**.
* Nécessite de "flasher" un interpréteur **MicroPython** sur la carte.
## Set-Up
Le tutoriel peut être réalisé de deux manières:
### 1. Simulation
* Utiliser la plateforme **Wokwi**: `https://wokwi.com/`.
* Choisir la carte Raspberry Pico et spécifier MicroPython. Un lien direct avec les
premiers branchements est disponible.
### 2. Avec le Raspberry Pico Matériel
* **Souder des pattes** à la carte.
* **Fixer la carte** sur un breadboard et y connecter les composants nécessaires.
* **Installer et configurer** le logiciel **Thonny**.
## Documentation Utile
* **Langage de programmation MicroPython (SDK)**: `https://
datasheets.raspberrypi.com/pico/raspberry-pi-pico-python-sdk.pdf`
* **Datasheet du microcontrôleur RP2040**: `https://datasheets.raspberrypi.com/
rp2040/rp2040-datasheet.pdf`
## Structure d'un Programme (MicroPython)
Les programmes sont découpés en fonctions principales:
* `init()`: Exécutée une seule fois au démarrage (initialisation).
* `main_loop()`: La boucle principale, exécutée en permanence.
* `routines d'interruption`: Fonctions appelées sous des conditions spécifiques
(intervalle régulier, réception de données, changement d'état d'une broche en entrée).
```python
# ce qui se fait 1! fois au début
init()
while 1: # ce qui se fait en permanence
    main_loop()
# interruptions (exemples)
    def button_1_handler(): # routine lorsqu'on appuie sur le bouton 1
# ...
    def timer_1_handler(): # routine appellée à interval régulier
# ...
# ...
```
## Tutoriel Initialisation des Entrées/Sorties
### Configuration des Broches
* Les broches peuvent être configurées comme entrée, sortie, entrée analogique (via
**ADC**), ou pour des modules de communication (**SPI**).
* Le package `machine` est utilisé.
#### Exemple: Configurer une broche en sortie
```python
from machine import Pin
pin_x = Pin(1) # pin_x désigne la pin 1
pin_x.init(Pin.OUT) # que l'on configure en sortie
# Ou, en utilisant uniquement le constructeur:
pin_x = Pin(1,Pin.OUT) # pin_x désigne la pin 1 que l'on initialise en sortie
```
#### Initialiser plusieurs LEDs (broches 0 à 3)
```python
def init_leds():
    for i in range(4): # pin 0 à 3
        led = Pin(i)
        led.init(Pin.OUT)
```
### Fixer les Sorties Logiques
* Pour définir l'état logique d'une broche configurée en sortie:
* `pin_x.value(1)` (met la broche 1 à l'état logique '1').
#### Fixer l'état de quatre sorties à la fois
```python
def set_leds(x):
    for i in range(4): # pin 0 à 3
        led = Pin(i)
        led.value( (x>>i)%2 ) # La broche i prend la valeur du bit i de x
```
### Lire des Entrées Logiques (Bouton)
* **Bouton poussoir**: Connecté à la broche **GPIO4** vers la masse.
* **Configuration**: Broche en entrée avec une **résistance de pull-up interne**.
  * Non pressé: État logique '1'.
  * Pressé: État logique '0'.
#### Fonctions pour lire l'état du bouton
```python
def init_button():
    button = Pin(4)
    button.init(mode=Pin.IN,pull=Pin.PULL_UP)

def get_button():
    button = Pin(4)
    return button.value()
```
* **Important**: Pour une lecture continue, `get_button()` doit être appelée dans la
`main_loop()`.
## Opérations Logiques
* Opérateurs bit-à-bit en Python:
  * `<<`: Décalage à gauche
  * `>>`: Décalage à droite
  * `|`: OR
  * `&`: AND
  * `^`: XOR (Ou exclusif)
* Exemple: `x=x^15` change l'état de tous les bits (si `x` est sur 4 bits). `x=x^5`
changerait l'état des bits 0, 2 et 3 (car 5 = `0101` en binaire).
## Aspects Temporels
### Délais Bloquants
* **Méthode peu précise**: Utiliser une boucle `for` (`lose_some_time()`) pour un
délai (dépend du temps d'exécution).
* **Méthode précise mais bloquante**: Utiliser le package `utime`.
  * `utime.sleep_ms(500)`: Pause l'exécution pendant 500 millisecondes.
  * **Inconvénient**: Bloque le processeur, inadapté pour les tâches multiples.
### Interruptions par Minuteur (Timers)
* **Solution privilégiée pour le multitâche**.
* Permet d'appeler une fonction "callback" à une fréquence définie.
* Importe `Timer` du package `machine`.
#### Exemple de clignotement avec Timer
```python
from machine import Pin, Timer
# global leds # Assume leds is defined globally or passed
def timer_interrupt(timer1): # Fonction callback
    global leds
    leds = leds^15 # Inverse l'état des LEDs
    set_leds(leds)

def init_timer():
    timer1 = Timer()
    timer1.init(freq=2.0,mode=Timer.PERIODIC,callback=timer_interrupt) # Appelle à 2Hz
```
## Envois de Données
* Utiliser la fonction `print()` pour envoyer des données (par exemple, vers la console
Thonny).
### Formatage de Chaînes de Caractères
* Le formatage Python standard est utilisable, par exemple avec la méthode
`format()`.
```python
print("La valeur {:2.0f} est sur les leds".format(leds))
```
## Entrées Analogiques : Voltmètre
* Certaines broches peuvent être configurées comme **entrées analogiques**,
connectées à un **ADC** interne.
* **Conversion**: sur **12 bits**. Le résultat est stocké dans les **12 bits de poids
fort** d'une variable 16 bits.
* **Lecture**: `read_u16()` renvoie une valeur sur 16 bits.
* **Calcul de tension**:
  * Décaler le résultat de **4 positions vers la droite** (`>>4`) pour obtenir une
valeur entre 0 et 4095 (2^12-1).
  * `tensionV = (lecture_decalée) * 3.3 / (2**12)` (0V pour 0, 3.3V pour 4095).
* Importe `ADC` du package `machine`.
#### Exemple de lecture analogique
```python
from machine import Pin, Timer, ADC
# ...
def timer_interrupt(timer1):
    TensionIn = ADC(0) # Broche ADC(0)
    lecture = TensionIn.read_u16()>>4 # Lecture sur 16 bits, puis décalage
    tensionV = (lecture)*3.3/ (2**12) # Calcul de la tension
    print("Tension : {:1.2f}V".format(tensionV))
# ...
```
## Sortie Analogique (PWM - Pulse Width Modulation)
* Permet de créer un signal analogique à partir d'un signal numérique en modulant la
**largeur d'impulsion**.
* L'oeil humain perçoit une intensité lumineuse moyenne si la fréquence de
clignotement est suffisante (plusieurs dizaines de Hz).
### PWM logicielle (par interruption)
* Implémentation manuelle du PWM en utilisant des interruptions de timer.
* **Exemple**: Fréquence du timer à **2500 Hz**. `duty_cycle_pc` (0-100%)
détermine la proportion de temps où les LEDs sont allumées.
### PWM matérielle
* Les microcontrôleurs, y compris le RP2040, ont souvent des modules PWM dédiés qui
minimisent l'utilisation du processeur.
* Le Raspberry Pi Pico dispose de **8 modules PWM indépendants**, connectables à
n'importe quelle broche de sortie.
* Importe `PWM` du package `machine`.
#### Utilisation du module PWM matériel
```python
from machine import Pin, PWM
# ...
def init():
# ...
    pwm0 = PWM(Pin(0)) # Création d'un objet PWM lié à la broche 0
    pwm0.freq(20) # Configuration de la fréquence (ex: 20 Hz)
# ...
def main_loop():
# ...
    duty_cycle = 90 # Exemple
    pwm0 = PWM(Pin(0)) # Re-obtenir l'objet PWM (ou le passer globalement)
    pwm0.duty_u16( int(duty_cycle*65535/100) ) # Duty cycle dans la plage 0-65535
# ...
```
## Dimmer (PWM + ADC)
* Contrôler l'intensité lumineuse d'une LED (via PWM) à l'aide d'un potentiomètre (via
ADC).
* La valeur **16 bits** de l'ADC (`read_u16()`, plage 0-65535) peut être directement
utilisée comme valeur de `duty_u16()` du PWM.
* Fréquence PWM: **1000 Hz**. Fréquence de rafraîchissement de l'ADC: **2 Hz**
(via timer).
## Dimmer Sinusoïdal
* Varier l'intensité lumineuse de manière sinusoïdale au fil du temps.
* Utilise le module `math` (`math.sin`, `math.pi`).
* Un timer (`freq=50`) met à jour le `duty_cycle` sinusoïdalement.
* `duty_cycle = (0.5 + 0.5 * math.sin(math.pi * 2 * int_count / 100)) * 65535`
* La `main_loop` affiche une jauge textuelle de l'intensité.
## Interruptions sur Bouton
* Méthode plus efficace que le "polling" (lecture continue) pour détecter un changement
d'état.
* Exécute du code uniquement lorsqu'un événement spécifique se produit sur une
broche.
* Configure une interruption (`irq`) sur une broche: `pin.irq(trigger=Pin.IRQ_FALLING,
handler=button_handler)`.
  * `trigger=Pin.IRQ_FALLING`: Déclenche l'interruption sur une transition de 1 à 0
(lorsqu'un bouton avec pull-up est pressé).
  * `handler`: Fonction de rappel exécutée lors de l'interruption.
* **Anti-rebond (Debouncing)**: Nécessaire pour éviter plusieurs déclenchements
pour une seule pression. Utilise `time.ticks_ms()` pour implémenter un délai entre les
interruptions valides (ex: `> 500 ms`).
```python    
from machine import Pin
import time, utime

interrupt_flag=0
debounce_time=0
pin = Pin(4, Pin.IN, Pin.PULL_UP)
led = Pin(0, Pin.OUT)

def button_handler(pin):
    global led, interrupt_flag, debounce_time
    if (time.ticks_ms()-debounce_time) > 500: # Anti-rebond
        debounce_time=time.ticks_ms()
        print("Interruption Detectée")
        led.toggle() # Change l'état de la LED

pin.irq(trigger=Pin.IRQ_FALLING, handler=button_handler) # Interruption sur front descendant (appui)
while True:
    utime.sleep_ms(500) # La boucle principale peut faire autre chose
```
## Pour Aller Plus Loin
* Faire clignoter la LED embarquée sur la carte (GPIO25).
* Moduler l'intensité des LEDs sinusoïdalement et contrôler la fréquence du sinus avec un potentiomètre.
* Implémenter le phare avant de la voiture KITT avec 8 LEDs.