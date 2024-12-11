Thomas Girboux

2TL2

# Identification du problème
Ici j'utilise la comande links pour identifié si on arrive bien a connecté.
![Screenshot 2024-12-11 175802](https://github.com/user-attachments/assets/21424d7d-597c-4566-8270-3834cca4de39)
![Screenshot 2024-12-11 175746](https://github.com/user-attachments/assets/ff5c2735-c0a7-4cc5-a4e1-fbc7d0a04061)
![Screenshot 2024-12-11 175723](https://github.com/user-attachments/assets/0760b51d-850c-4b48-aac0-51a354025347)
</br >

L'execution de ces deux commandes nous donne seulement la page WWW comme montrer au dessus alors que seulement le www devrait y connecté.
# Collecte des symptômes
Ici je fais une analyse de trace entre le switch et le serveur pour regarder les ports que les packets utilise.
![Screenshot 2024-12-11 181605](https://github.com/user-attachments/assets/d3f2efd2-ce04-40ae-a140-b42277231ff1)
![Screenshot 2024-12-11 182128](https://github.com/user-attachments/assets/b4e3414c-bfa2-4d57-a117-f6a291215aea)

## Analyse:
TCP:

* Lors de l'executions de la commande "links http://www.woodytoys.lab/" on voit que le port utilisé lors de l'echange est le port 80 qui est bien le 
comportement voulu.
* Par contre le meme port est utilisé pour "links http://blog.woodytoys.lab/" qui est correct pour HTTP, mais semble indiquer une absence de distinction entre les deux sous-domaines (www et blog) ou un le port de blog qui est mal configuré.

## Apache2ctl -S
Je fait la commande "apache2ctl -S" sur le serveur pour voir les ports utilisé.

![Screenshot 2024-12-11 190553](https://github.com/user-attachments/assets/c2156781-370d-416d-8f88-128c9e92a53e)

On voit ici que le blog a été configuré pour utilisé le port 8000.

# Description du problème
Le sous-domaine blog.woodytoys.lab n'est pas accessible sur le port 80, car il est configuré pour fonctionner sur le port 8000. Cela signifie que les deux configurations sont bien distinctes, mais la requête envoyée pour http://blog.woodytoys.lab utilise le port 80 par défaut, ce qui entraîne une réponse incorrecte. Si vous utilisez une commande comme links http://blog.woodytoys.lab/, elle tente d'accéder à ce sous-domaine sur le port 80, ce qui explique pourquoi cela ne fonctionne pas comme prévu. 

# Proposition de solution
Localisez le fichier de configuration dans /etc/apache2/sites-available/blog.woodyto
ys.lab.conf, et modifiez le port d’écoute : 

![Screenshot 2024-12-11 191131](https://github.com/user-attachments/assets/0df2be47-f94e-4f4e-9ef2-af139ee8ed11)

Apres avoir fais ca on voit ici que il fonctionne.

![Screenshot 2024-12-11 191301](https://github.com/user-attachments/assets/aed3450a-7163-4e35-9535-ab655b9c408c)
