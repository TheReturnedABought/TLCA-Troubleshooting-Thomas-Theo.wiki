Théo Cahuzac

2TL2

# Identification du problème
Lorsque l'on effectue une recherche avec l'URL https://www.woodytoys.lab, le site refuse de s'afficher. Par contre, si l'on cherche https://www.woodytoys.lab/index.html, la page d'accueil s'affiche correctement. Quant au blog, tout fonctionne normalement.

# Collecte des symptômes
Tout d'abord, si le blog n'est pas affecté, cela signifie que si des fichiers sont la cause du problème, ce ne sont pas ceux du blog.

**Premier outil** : Exécution de links https://www.woodytoys.lab. Sur la capture d'écran, on peut voir l'erreur suivante : "Erreur 404 : fichier non trouvé".
![Capture d’écran du 2024-12-11 09-29-06](https://github.com/user-attachments/assets/30ae1db9-3d6a-4918-a4f1-ad34e6daf258)
Cela signifie qu'en tentant d'afficher la page web, le serveur a cherché le fichier HTML de la page d'accueil, mais ne l'a pas trouvé.
![Capture d’écran du 2024-12-11 09-31-47](https://github.com/user-attachments/assets/02030be5-70e8-46b7-8fb5-3feabf88a879)


**Deuxième outil** : Analyse des logs. J'ai consulté le fichier /var/log/apache2/www/error.log et l'on constate que l'erreur 404 est bien présente.

**Troisième outil** : Exécution de apache2ctl -S pour vérifier si le programme Apache est bien configuré.
![Capture d’écran du 2024-12-11 09-32-26](https://github.com/user-attachments/assets/ee00687d-7ad7-46b5-8932-964d0e5cac48)
Et tout est correct, pas de problème.

Donc ce qui ressort, c'est que le fichier n'est pas trouvé alors qu'il existe bel et bien. Le blog n'est pas affecté par ces problèmes et le fichier de base apache2.conf est correct.

# Description du problème 
Le problème m'a donné matière à réfléchir car un peu complexe. Le serveur www ne trouve pas le fichier index.html. Cependant, lorsque l'on précise dans l'URL qu'on veut le fichier, il nous est bien envoyé, ce qui signifie qu'il existe bel et bien. Mais que la configuration n'est pas bonne.
Après un peu de réflexion et de relecture du cours, j'ai compris que pour qu'un serveur puisse délivrer une page web de "garde" au utilisateur sans que ceux-ci ne doivent explicitement la demander. il exiiste une directive précise qui donne cette page par défaut. Donc si cette page est érroné, plus rien ne s'affiche.

J'ai vérifié dans la configuration du site www et, en effet, dans la directive DirectoryIndex, la valeur spécifiée est home.html. La même directive se trouve dans le fichier dir.conf, mais cette fois-ci avec le bon fichier : index.html.

**Que se passe-t-il exactement ?** Lorsque l'on envoie une requête avec l'URL http://woodytoys.lab sans spécifier de chemin, le fichier par défaut qui nous est renvoyé est celui indiqué dans la directive DirectoryIndex, c'est-à-dire home.html. Or, ce fichier n'existe pas, ce qui provoque l'erreur 404 "fichier non trouvé".

Le blog fonctionne bien car dans le fichier dir.conf, la directive DirectoryIndex est bien définie avec index.html.


# Proposition de solution
Renommer la ligne home.html en index.html, ou bien renommer le fichier index.html en home.html et ajuster la directive DirectoryIndex dans dir.conf. Cependant, la première solution semble préférable.

Après avoir redémarré le service, tout refonctionne correctement.

![Capture d’écran du 2024-12-15 02-30-14](https://github.com/user-attachments/assets/d0c35c69-9288-42b3-b830-130e945476ca)


