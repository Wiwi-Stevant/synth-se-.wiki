# list (liste) :
Python : liste ordonnée, modifiable, accepte doublons.
JS équivalent : Array.
```py
py_list = [1, 2, 2, "a"]
let js_array = [1, 2, 2, "a"];
```
> Tu peux parcourir avec for, ajouter (append en Python, push en JS), supprimer, etc.
## métode
### ajouter 
* `.append(...)` -> ajoute a la fin 
* `.extend([...,...])` -> ajoute plusieur element 
* `.insert(3,...)` -> ajoute a une position précise (ici 3)

### supprimer
* `.remove(3)` -> supprime la valeur 3
* `.pop()` -> supprime le derniere element 
* `.pop(3)` -> supprime le troisieme element 
* `.clear()` -> supprime tout le contenu

### modifie / trie 
* `.sort()` -> trie croisant
* `.sort(reverse=True)` -> trie décroisant
* `.reverse()` -> inverse l'ordre

### selection 
* `.index(...)` -> donne l'index d'une valeur
* `.count(...)` -> donne nombre de fois que cette element se presante
* `len(...)` -> donne la longeur de l'element

***

# tuple (n-uplet) :
Python : comme une liste, mais immuable (on ne peut pas modifier les éléments).
JS équivalent : pas d’équivalent direct → le plus proche est un Array gelé avec
Object.freeze, ou bien utiliser un tableau constant.
```py
py_tuple = (1, 2, 3)
const js_tuple_like = Object.freeze([1, 2, 3]);
```
> Sert surtout quand tu veux garantir que les données ne changent pas.
## metode 
### selection 
* `.index(...)` -> donne l'index d'une valeur
* `.count(...)` -> donne nombre de fois que cette element se presante
* `len(...)` -> donne la longeur de l'element

***

# set (ensemble) : 
Python : collection non ordonnée, sans doublons.
JS équivalent : Set.
```py
py_set = {1, 2, 3, 3}
# → {1, 2, 3}
let js_set = new Set([1, 2, 3, 3]);
// → Set {1, 2, 3} 
```
> Idéal pour éliminer les doublons, tester rapidement l’appartenance.
## metode 
### ajout
* `.add(...)` -> ajoute l'element 
* `.update([5,6])` -> ?

### supprimer
* `.remove(3)` -> supprime la valeur 3
* `.discard(...)` -> ?
* `.pop()` -> supprime un element **aléatoire** 
* `.clear()` -> supprime tout le contenu

***

# dict (dictionnaire) :
Python : structure clé → valeur, modifiable.
JS équivalent : Object ou Map.
```py
py_dict = {"nom": "Alice", "age": 25}
let js_obj = { nom: "Alice", age: 25 };
let js_map = new Map([["nom", "Alice"], ["age", 25]]);
```
## metode
### ajouter/ modifier
* `...["a"] = 10` -> apliquer / changer la valeur d'une clef 
* `.update({"b": 20})` -> 

### supprimé 
* `.pop("a")` -> 
* `del ...["b"]` -> 
* `.clear()` -> 

### selection
* `.keys()` -> 
* `.values()` -> 
* `.items()` -> donne (clées, vlaues)
* `len(...)` -> 

***

# Tableau comparatif :

| Python | JS | Ordonné | Modifiable | Doublons | Usage principal |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| list | arrey | V | V | V | Séquence générique |
| tuple| ... | V | X | V | Séquence figée |
| set | set | X | V | X | Éliminer doublons |
| dict | object | V | V | Clés uniques | Associer clé → valeur|

***

# lambda
c'est une fonction anonyme 
```py
def plus_2(nbr):
    return nbr +2
```
=
```py
lambda nbr : nbr +2
```

***

# fonction integrer 
* `min()` -> valeur min
* `max()` -> valeur max
* `len()` -> longeur
* `sum()` -> somme des valeur
* `round()` -> 
* `sorted()` -> retourne une liste trier
* `type()` -> 
* `isinstance()` -> 
* `abs()` -> 
* `any()` -> retourne `True` si au moin un element correspond
* `all()` -> retourne `True` si tout les element correspondent

## exemple avec les lambda :
```py
etudiants = [
    {"nom": "Bob", "age": 25},
    {"nom": "Alice", "age": 30},
    {"nom": "Charlie", "age": 20}
]

liste_trier = sorted(
    etudiants,
    key=lambda x: x["age"],
    reverse=True
)
print(list_trier)
```
`[{'nom': 'Alice', 'age': 30}, {'nom': 'Bob', 'age': 25}, {'nom': 'Charlie', 'age': 20}]`
### Explication : 
* On cree une variable `liste_trier` qui vas contenir la liste `etudiants` trier de maniere décroisante grace a `sorted()`.  
* Dans `sorted()` nous mettons 3 chose : 
  * la liste que nous voulons trié `etudiants`
  * la fonction qui vas nous permettre de faire le tri `key`
    * nous mettons une fonction `lambda` a l'interieur mais on peux tres bien mettre une fonction prédéfinis ou encore rien mettre pour faire une trie basique
      * nous mettons la valeur `x` comme parametre (`lambda x : `) donc pour chaque element de `etudiants` vas être stocker dans **x**.
      * ensuite nous mettons `x["age"]` pour indiquer ce que nous retournons (**ce qui vas être utiliser** pour le trie)
  * un parametre (optionnel) qui vas donner des infos supplémentaires sur le tri 
    * ici nous utilisons `reverse` que nous mettons a **True** pour inverser l'ordre du trie

si on veux uniquement prendre le nom on dois rajouter 
```py
nom = [x["nom"] for x in liste_trier]
print(nom)
```
`["Alice","Bob","Charlie"]`
### Explication : 
on choisi l'element que nous voulons dans la boucle (ici `x["nom"]` donc tout les noms) ensuite on fait la boucle sur toute la liste `liste_trier` et on met l'element dans la variable `nom`

***

# condition ternaire 
moyens plus court d'ecrire des petite condition
```py
if (a > b):
    return True
else : 
    return False
```
=
```py
True if a > b else False
```

***