*(Dans l'énoncé, il est marqué « pour une des missions », donc je ne sais pas si je devais toutes les documenter ici.)*

### Mission 3

Pour la mission 3, l'objectif était d'ajouter un produit au panier, mais que celui-ci ait une valeur négative.

Pour ce faire, j'ai d'abord ouvert Burp et le site cible. J'ai intercepté tout le trafic qui y passait et, par conséquent, intercepté la requête `/api/BasketItems`.

Avant de la laisser passer, il faut modifier la valeur du produit afin que, lorsque la requête sera envoyée, la valeur du produit soit négative. On laisse ensuite passer la requête et on procède au checkout.

*(Voir le screen pour les preuves.)*

Ici, la faille se trouve dans la logique métier. Le programme vérifie uniquement le type de la donnée envoyée par le client, mais pas sa valeur. Aucun test n'est effectué pour vérifier qu'il s'agit bien d'une valeur positive ou égale à zéro.

La règle à retenir est qu'il ne faut jamais faire confiance aux requêtes envoyées par les utilisateurs.                     
