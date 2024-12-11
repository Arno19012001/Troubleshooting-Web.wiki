# Identification du problème : 

La page www.woodytoys.lab est accessible via la commande links sans aucun problème et s'affiche normalement.

![Capture d'écran 2024-12-11 130704](https://github.com/user-attachments/assets/2c5a3b58-2b2f-4d6e-8fcb-cc56db636752)

![Capture d'écran 2024-12-11 130642](https://github.com/user-attachments/assets/c449ccf2-97fc-4d60-b04f-4b958c68f2b7)

La page blog.woodytoys.lab est accessible avec la commande links sans aucun problème. Cependant elle ne s'affiche pas normalement le mot "blog" devrait être affiché à la place de "WWW", cela indique probablement un problème dans la configuration du serveur web ou dans le contenu de la page que l'outil links tente d'afficher.

![Capture d'écran 2024-12-11 131146](https://github.com/user-attachments/assets/fd399d43-ff63-44b5-8a41-5f3f3df6bdd3)

![Capture d'écran 2024-12-11 131223](https://github.com/user-attachments/assets/81bb5fb3-7901-4b82-808c-f2aff4adea17)

# Collecte des symptômes : 

## L'outil ping : 

Les ping vers www.woodytoys.lab et blog.woodytoys.lab ont fonctionnés.

![Capture d'écran 2024-12-11 142104](https://github.com/user-attachments/assets/387c8318-5956-4bc4-98be-532186cee477)

![Capture d'écran 2024-12-11 142146](https://github.com/user-attachments/assets/9fed7135-9075-4475-bd86-ed1ad516598b)

## L'outil dig : 

Les dig vers www.woodytoys.lab et blog.woodytoys.lab ont fonctionnés.

![Capture d'écran 2024-12-11 142442](https://github.com/user-attachments/assets/324f242e-bda2-4c6b-b900-693a8d2e7168)

![Capture d'écran 2024-12-11 142537](https://github.com/user-attachments/assets/88f2d410-dde4-40ca-b84f-22b05c8a7074)

## Capture Wireshark : 

Je fais une capture Wireshark entre le switch et le serveur web et je fais ma requête http sur le poste direction vers le domaine blog.woodytoys.lab. On peut voir que la requête se passe sans problème. Le code 200 OK nous le confirme. 

![Capture d'écran 2024-12-11 143327](https://github.com/user-attachments/assets/fc1404c3-3703-4492-9ffd-cf286efde74c)

## L'outil netstat : 

J'effectue un ```netstat -nltpu``` sur le serveur web.

![Capture d'écran 2024-12-11 145132](https://github.com/user-attachments/assets/8a25e27f-3d47-4c03-8b52-fa891fe19843)

Attention !!! D'après la capture d'écran, on peut voir que le serveur Apache est en écoute sur deux ports : 80 (port standard HTTP) et 8000. Le port 80 est le port par défaut pour les connexions HTTP. Si je veux accéder à http://blog.woodytoys.lab, c'est normalement ce port qui est utilisé. Vu que le links ne renvoie pas le contenu attendu il est possible que le contenu attendu pour blog.woodytoys.lab soit servi sur le port 8000 au lieu du port 80. 

Si "www" est affiché sur le port 80 et "blog" est configuré sur le port 8000, le comportement observé pourrait être dû à :

Une mauvaise configuration des Virtual Hosts ou une absence de redirection ou un oubli de standardisation

## Commande apache2ctl -S

J'utilise cette commande pour vérifier la configuration du serveur ce qui me donnera plus d'informations.

![image](https://github.com/user-attachments/assets/c1ada16a-9ab8-4f4b-ba83-810edb7cf3cc)

On peut voir que [www.woodytoys.lab](http://www.woodytoys.lab/) écoute bien sur le port 80 mais que ce n'est pas le cas de blog.woodytoys.lab, qui lui, écoute sur le port 8000. Ce n'est pas normal!

Il faut donc vérifier si le site blog est configuré sur le port 8000.

Cela nous apportera 2 informations si ce test réussi :

-cela nous confirmera qu'il existe un virtualHost pour le site blog
-cela nous confirmera qu'il est simplement configuré sur le mauvais port (8000 à la place du port 80)

Je teste donc la connection sur le port 8000:

![image](https://github.com/user-attachments/assets/d38fb4c5-db36-408f-bb05-691e624fe569)


![image](https://github.com/user-attachments/assets/3e6a7f75-8949-480d-8b3d-cbc47035a3cb)

Cela fonctionne bien ce qui confirme les hypothèses.

## Vérification du fichier de conf du virtual host blog : 

J'affiche la configuration du fichier de configuration du virtual host blog avec la commande ```cat /etc/apache2/sites-available/blog-woodytoys-lab.conf```.

![Capture d'écran 2024-12-11 144408](https://github.com/user-attachments/assets/b685d618-c481-49bb-ba64-0651f753010b)

On peut voir dans le fichier que c'est le port 8000 qui est attribué au virtual host blog au lieu du 80.

# Description du problème : 

L'erreur se trouve dans le fichier de configuration du virtual host blog.woodytoys.lab où le port donné est le 8000 au lieu du 80.

# Proposition de solution : 

Il suffit de modifier la configuration du fichier de configuration avec la commande ```nano /etc/apache2/sites-available/blog-woodytoys-lab.conf``` et de remplacer 8000 par 80 pour que le contenu attendu sur blog soit servi sur le port 80.

![Capture d'écran 2024-12-11 150353](https://github.com/user-attachments/assets/c56f09bc-e10e-400a-9f6d-fadd31cf9017)

Il faut pas oublier de relancer apache après avoir modifié la configuration avec ```apache2ctl restart```

Je vérifie maintenant si la page blog.woodytoys.lab s'affiche correctement.

![Capture d'écran 2024-12-11 152842](https://github.com/user-attachments/assets/45b8410e-a25a-42f9-990e-0c72f4206d1b)

![Capture d'écran 2024-12-11 152829](https://github.com/user-attachments/assets/272cae9e-377c-446d-a66e-a7c6bdbf1f22)

La page est accessible et s'affiche correctement. Le problème est donc résolu.

 





 















