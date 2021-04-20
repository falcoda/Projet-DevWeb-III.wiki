## User storie personelle 1

**(I) En tant qu'utilisateur inscrit je souhaite pouvoir me connecter afin d'enregistrer mes choix de matériels.**

Description : 
Quand nous allons sur le site en tant qu'utilisateur inscrit je pourrai me connecter en entrant mon adresse mail et  mon mot de passe. Le client ira voir dans la base de données si l'adresse mail existe, et si elle existe, regarde si le mot de passe correspond bien avec l'adresse mail.


## Eléments présents 

* un input pour entrer son adresse mail
* un input pour entrer son mot de passe
* un bouton "connexion"

## Fonctionnalités

* Lorsque l'utilisateur appuie sur le bouton connexion, cela vérifie si l'adresse mail comporte bien un "@" et un ".".
* Lorsque l'utilisateur appuie sur le bouton connexion, cela va voir dans la DB si l'adresse mail et le mot de passe existent et se correspondent.
* Le serveur renvoie la réponse booléenne de si l'utilisateur a tapé les bons identifiants.
* L'utilisateur est maintenant connecté sur son client.

## Utilisation d'API 

Afin de faire sa requête vers le serveur, l'utilisateur utilise l'API suivante
| Description  | Endpoint | Paramètre | Méthode | Réponse |
| ------------- | ------------- |  ------------- | ------------- | ------------- |
| Demande de connexion au serveur | `/connexion` | adresse mail + mot de passe | GET| renvoie un réponse booléenne de si l'adresse mail et le mot de passe existent et se correspondent |

## User storie personelle 2

**18. (I et R) En tant qu'utilisateur je souhaite garder la connexion à mon compte avec un cookie lorsque je change de page sur le site ou lorsque je ferme et réouvre mon navigateur internet.**

Si l'on change de page ou si l'on ferme et réouvre le navigateur/onglet lorsque l'on se connecte à son compte cela nous déconnecte de celui-ci donc nous avons besoin de mettre en place un cookie pour que le navigateur retienne qu'il doit rester sur ce compte. Grâce à cela nous pourrons naviguer sur les pages tout en restant connecté.


## Prérequis

* Pouvoir s'inscrire en tant qu'utilisateur.
* Pouvoir se connecter à son compte.

## Emplacement de la fonctionnalité

* Sur la page d'authentification lorsqu'on s'inscrit

       Cela crée et change le cookie dès que l'on appuie sur le bouton d'inscription.

* Sur la page d'authentification lorsqu'on se connecte

       Cela crée et change le cookie dès que l'on appuie sur le bouton de connexion.

* Lors de l'ouverture d'une page

       Le cookie est chargé dès que l'on ouvre une page du site.

* Lors d'un changement de page

       Le cookie est chargé dès que l'on clique sur un lien vers une autre page du site.

## Fonctionnalités

* Création du cookie

      Le cookie est créé via la fonction SetCookie présente dans authentification.js lors de l'inscription et la connexion (donc seulement via la page d'authentification).
      La fonction SetCookie contient les paramètres suivants:
          - Objet string contenant le nom du cookie. (name)
          - Objet string contenant la valeur du cookie. (value)
          - Objet de date contenant les données d'expiration du cookie. Si omis ou nul, expire le cookie à la fin de la session en cours. (expires)
          - Objet string indiquant le chemin pour lequel le cookie est valide. S'il est omis ou nul, utilise le chemin du document appelant. (path)
          - Objet string indiquant le domaine pour lequel le cookie est valide. S'il est omis ou nul, utilise le domaine du document appelant. (domain)
          - Valeur booléenne (vrai / faux) indiquant si la transmission du cookie nécessite un canal sécurisé (HTTPS). (secure)

* Chargement du cookie

      Le cookie est chargé via la fonction GetCookie présente dans cookie.js qui est appelé dans chaque page du site.
      La fonction GetCookie contient les paramètres suivants:
          - Objet string contenant le nom du cookie. (name)
          - Objet string contenant la valeur du cookie ou 'null' si le cookie n'existe pas. (returns)

## Maquette 

Lorsqu'on a un cookie chargé :

![Capture quand le cookie est chargé (1)](https://zupimages.net/up/21/15/djct.png)

Lorsqu'on a pas de cookie chargé :

![Capture quand le cookie est chargé (1)](https://zupimages.net/up/21/15/iem4.png)
