### Architecture
* le ZONEUR utilise le framework ruby on rails pour diffuser les informations sur internet
* un client de test est maintenu sur http://zone.zouig.org affin d'en voir l'avancement sans avoir besoin de l'installer.
* il fonctionne sur des données de test qui peuvent être non pertinentes

### Connection
* le ZONEUR est connecté à la base de données MYSQL qui lui fourni rapidement les différents éléments de configuration disponibles Format(typeItem, value, inc)
* il est aussi connecté à la base de triplets RDF 4Store que j'utilise pour gérer toute la base d'annotation => http://taboogeek.zouig.org:8081/status/

### Premier test
* on peut voir le résultat d'annotation sur http://zone.zouig.org/rssfeed/index