# Identification du problème

La page www.woodytoys.lab est inaccessible via la commande links mais la page blog.woodytoys.lab s'affiche normalement.

![Capture d'écran 2024-12-08 190318](https://github.com/user-attachments/assets/5ded7e9d-303b-43a1-9d12-6c6692f1658b)
![Capture d'écran 2024-12-08 190303](https://github.com/user-attachments/assets/108fd47a-4977-42fb-beae-0d06ec5501bf)

![Capture d'écran 2024-12-08 190329](https://github.com/user-attachments/assets/7637b538-50b1-4d76-9073-c00b66279d1e)
![Capture d'écran 2024-12-08 190337](https://github.com/user-attachments/assets/dd77f101-6664-4073-8676-92bfba1e2f65)


# Collecte des symptômes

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

La capture Wireshark ne fait que confirmer la première observation avec le code http 404 pour la requête GET / HTTP/1.1 sur le domaine www.woodytoys.lab et le code 200 pour la même requête sur le domaine blog.woodytoys.lab. En effet, avec un "GET / HTTP/1.1" le "GET" informe l'action à effectuer, le "/" indique le chemin de la ressource demandé et "HTTP/1.1" indique la version du protocole HTTP que le client utilise. Ici étant donné que le problème est lié à l'URI, je vais m'intéresser au chemin de la ressource sur le serveur web. Lorsque l'on demande un "GET /" cela veut dire que l'on veut la ressource par défaut du nom de domaine demandé ("www.woodytoys.lab"). Je vais m'intéresser au paramètre DocumentRoot et DirectoryIndex dans les fichiers de configurations apache.

![Capture d'écran 2024-12-08 192041](https://github.com/user-attachments/assets/79113313-cb93-4251-887f-886ed79187a7)

![Capture d'écran 2024-12-08 192355](https://github.com/user-attachments/assets/bcba0e1f-c65d-4697-bbba-c6a1501fb5a5)

![Capture d'écran 2024-12-08 192732](https://github.com/user-attachments/assets/3eee2c05-4469-4f1e-a121-05f64ca2a56e)

## vérification de l'URI

### vérification du DocumentRoot

Ici la valeur donnée est "/var/www/html/www". Et après vérification, le répertoire existe.

![Capture d'écran 2024-12-10 204205 (1)](https://github.com/user-attachments/assets/37dd1377-ce74-4953-92e3-df9435cd65e6)

![Capture d'écran 2024-12-10 204509](https://github.com/user-attachments/assets/d6ea3d18-f58d-405b-94c4-221b588cc5da)

### vérification de l'existence du fichier html

On peut voir qu'un fichier html est bien présent (index.html) dans le DocumentRoot de notre VirtualHost www.woodytoys.lab et contient bien le code d'une page html très simpliste.

![Capture d'écran 2024-12-10 204601](https://github.com/user-attachments/assets/52fecad8-79b5-47b6-b697-2690d33a44ae)

![Capture d'écran 2024-12-10 204618](https://github.com/user-attachments/assets/b0af7eb2-f5de-4620-b776-286c0348e2e3)

### vérification du DirectoryIndex

Habituellement, le paramètre DirectoryIndex prend la valeur par défaut "index.html" mais ici elle a été rentrée manuellement avec la valeur "home.html".

![Capture d'écran 2024-12-10 204205 (2)](https://github.com/user-attachments/assets/6112f01d-77a4-4c97-9f5a-8859ff2b6d3e)


# Description du problème 

L'erreur ce trouve dans le référencement de la page dans le serveur web. Soit il aurait fallu nommé la page html "home.html", soit il aurait fallu garder la valeur par défaut du paramètre DirectoryIndex.

# Proposition de solution  

Je propose de laisser la valeur par défaut du paramètre DirectoryIndex pour que le fichier "index.html" soit correctement référencé par le serveur web.

![Capture d'écran 2024-12-11 095710](https://github.com/user-attachments/assets/912ece90-dfaa-4bd3-a8cd-07cb4b66e01c)

Il faut ensuite relancer le programme apache avec la commande "apache2ctl reload" ou "apache2ctl restart".

![Capture d'écran 2024-12-11 095744](https://github.com/user-attachments/assets/77451ba0-6d90-42cd-9b09-486b7451e6d1)

On peut enfin vérifier l'accès à la page www sur un client.

![Capture d'écran 2024-12-11 095806](https://github.com/user-attachments/assets/3de5220e-3398-4b24-867d-a089dbbf28af)
![Capture d'écran 2024-12-11 095815](https://github.com/user-attachments/assets/59df5fef-aa9c-4cd6-b0fd-22c0bca2a7b0)
