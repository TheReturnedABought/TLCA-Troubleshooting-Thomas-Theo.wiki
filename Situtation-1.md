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

# Description du problème

# Proposition de solution