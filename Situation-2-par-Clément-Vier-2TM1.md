# Identification du problème
Expliquez, du point de vue de l'utilisateur, ce qui ne marche pas dans l'infrastructure.  Utilisez pour cela les outils utilisateurs (ping, links, mutt, ...) et montrez les outputs obtenus.  

La page www.woodytoys.lab est inaccessible via la commande links mais la page blog.woodytoys.lab s'affiche normalement.

![Capture d'écran 2024-12-08 190318](https://github.com/user-attachments/assets/5ded7e9d-303b-43a1-9d12-6c6692f1658b)
![Capture d'écran 2024-12-08 190303](https://github.com/user-attachments/assets/108fd47a-4977-42fb-beae-0d06ec5501bf)

![Capture d'écran 2024-12-08 190329](https://github.com/user-attachments/assets/7637b538-50b1-4d76-9073-c00b66279d1e)
![Capture d'écran 2024-12-08 190337](https://github.com/user-attachments/assets/dd77f101-6664-4073-8676-92bfba1e2f65)


# Collecte des symptômes
Quels outils d'investigation sont intéressants dans cette situation ? Pour chacun d'eux : 

Nommez-le
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
Donnez un screenshot de l'output obtenu 
Indiquez ce que vous déduisez de cet output
Liste des outils : Wireshark, ping, traceroute, ip a, dig/nslookup, netstat, affichage de fichiers systèmes, affichage de logs, nmap, ... 

## code http

On a déjà une information renvoyée par le serveur web via le code http. Ici, on a le code 404 (not found) qui indique que la ressource demandée n’a pas été trouvée à l’URI indiquée.

![Capture d'écran 2024-12-08 190303 (1)](https://github.com/user-attachments/assets/9eeaf3b7-79e4-4d7d-ba3d-419b50e6b6cb)

## ping

Les ping vers www.woodytoys.lab et blog.woodytoys.lab ont fonctionnés.

![Capture d'écran 2024-12-08 191421](https://github.com/user-attachments/assets/113c202f-608c-4482-8b6b-a4557ab1dd8b)

## dig

Les dig vers www.woodytoys.lab et blog.woodytoys.lab ont fonctionnés. On peut même voir que pour l'adresse du blog, le dns nous a directement envoyé deux RR: le CNAME et l'adresse IPv4 correspondant au CNAME. Le dns prévois que le client aura aussi besoin de l'adresse ip et l'envoie avec pour gagner du temps. 

![Capture d'écran 2024-12-08 191441](https://github.com/user-attachments/assets/24eefcba-106b-4e32-b5cd-d1878ca9395c)

![Capture d'écran 2024-12-08 191455](https://github.com/user-attachments/assets/a2c57de0-97d3-4ba6-b6e9-65b83cac920f)


## capture Wireshark

La capture Wireshark ne fait que confirmer la première observation avec le code http 404 pour la requête GET / HTTP/1.1 sur le domaine www.woodytoys.lab et le code 200 pour la même requête sur le domaine blog.woodytoys.lab.

![Capture d'écran 2024-12-08 192041](https://github.com/user-attachments/assets/79113313-cb93-4251-887f-886ed79187a7)

![Uploading Capture d'écran 2024-12-08 192355.png…]()

![Capture d'écran 2024-12-08 192732](https://github.com/user-attachments/assets/3eee2c05-4469-4f1e-a121-05f64ca2a56e)

## 

# Description du problème 
Où se trouve l'erreur?   
Quel est le lien entre les symptômes et cette erreur? 

# Proposition de solution 
Que faire pour régler le problème? 
Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 