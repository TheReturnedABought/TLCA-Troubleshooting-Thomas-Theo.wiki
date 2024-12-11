Théo Cahuzac

2TL2

### Identification du problème
si l'on fait une recherche avec l'url https://www.woodytoys.lab le site refuse de s'afficher, par contre si l'on cherche https://www.woodytoys.lab/index.html la page d'accueil s'affiche bien. Quant au blog tout va bien.

### Collecte des symptômes
Tout d'abord si le blog n'est pas affecter çela veut dire que si des fichiers sont la cause du problème ca ne sera pas ceux du blog.

**Premier outil** : links https://www.woodytoys.lab, sur le screenshot on peut voir : "erreur 404 file not found".
![Capture d’écran du 2024-12-11 09-29-06](https://github.com/user-attachments/assets/30ae1db9-3d6a-4918-a4f1-ad34e6daf258)
Ce qui signifie que en voulant afficher la page web le serveur a été chercher le fichier html qui sert de page d'accueil mais ne la pas trouvé.
![Capture d’écran du 2024-12-11 09-31-47](https://github.com/user-attachments/assets/02030be5-70e8-46b7-8fb5-3feabf88a879)


Deuxième outil : les logs, J'ai été voir dans le dossier /var/log/apache2/www/error.log et l'on voit encore une fois que l'erreur 404 est présente


Troisième outil : apache2ctl -S pour vérifier si le programme apache est bien configurer.
![Capture d’écran du 2024-12-11 09-32-26](https://github.com/user-attachments/assets/ee00687d-7ad7-46b5-8932-964d0e5cac48)
Et tout est correct, pas de problème.

Description du problème 
Le problème semble assez clair, le serveur www ne trouve pas le fichier index.html sauf que quand on précise dans l'url que l'on veut l'avoir, celui ci nous est envoyé. Ce qui signifie qu'il existe bel et bien. Donc la seule hypothèse probable est que l'on donne le mauvais nom a la page ou en tout cas un autre fichier.



