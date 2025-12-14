# list (liste) :
Python : liste ordonnée, modifiable, accepte doublons.
JS équivalent : Array.
```py
py_list = [1, 2, 2, "a"]
let js_array = [1, 2, 2, "a"];
```
> Tu peux parcourir avec for, ajouter (append en Python, push en JS), supprimer, etc.

# tuple (n-uplet) :
Python : comme une liste, mais immuable (on ne peut pas modifier les éléments).
JS équivalent : pas d’équivalent direct → le plus proche est un Array gelé avec
Object.freeze, ou bien utiliser un tableau constant.
```py
py_tuple = (1, 2, 3)
const js_tuple_like = Object.freeze([1, 2, 3]);
```
> Sert surtout quand tu veux garantir que les données ne changent pas.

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

# dict (dictionnaire) :
Python : structure clé → valeur, modifiable.
JS équivalent : Object ou Map.
```py
py_dict = {"nom": "Alice", "age": 25}
let js_obj = { nom: "Alice", age: 25 };
let js_map = new Map([["nom", "Alice"], ["age", 25]]);
```
# Tableau comparatif :

| Python | JS | Ordonné | Modifiable | Doublons | Usage principal |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| list | arrey | V | V | V | Séquence générique |
| tuple| ... | V | X | V | Séquence figée |
| set | set | X | V | X | Éliminer doublons |
| dict | object | V | V | Clés uniques | Associer clé → valeur|

# méthode : 
