J'utilise pour le proof of concept un serveur dédié loué à la société OVH: http://www.kimsufi.com/fr/

Le serveur me donne une grande flexibilité quand à l'allocation des resources et je peux ainsi laisser tourner en permanence le workflow d'annotation. Le workflow d'annotation est lancé toutes les 5 minutes à l'aide d'un script bash qui vérifie si une autre exécution est déjà en cours et qui lance la nouvelle si rien n'est dejà lancé sur le serveur.

Nous disposons du EndPoint Sparql d'une part.
D'autre part pour mettre en ligne l'application RubyOnRails servant de preuve de concept j'utilise le frontend Passenger couplé à Apache qui me permettent d'avoir un service efficace et de type pro.

