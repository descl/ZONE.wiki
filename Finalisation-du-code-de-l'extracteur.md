L'extracteur de connaissance est maintenant opérationnel:

* **Tests unitaires:** j'ai ajouté cette notion qui est très importante dans le projet car elle permet de s'assurer que les services d'annotation sont bien fonctionnels et qu'ils répondent les informations voulus.
* **Système de configuration**: on peut maintenant ajouter de nouveaux flux rss sans avoir à modifier le code java! Un fichier texte de configuration suivant les normes standarts va permettre de tout configurer et ca c'est cool pour avoir un workflow générique!
* **Le stockage des informations** RDF se fait maintenant non plus sur des fichiers rdf mais sur le serveur de triplets 4store qui va permettre de connecter les deux workflows et de fournir des composantes scalables et pouvant montrer en charge.