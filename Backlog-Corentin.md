## User storie personelle 1 

**5 (NI et I) En tant qu'utilisateur je souhaite pouvoir contacter l'ASBL facilement afin de pouvoir poser d'éventuelles questions.**

Etant donné que je suis un potentiel futur client, quand je me rend sur l'onglet contact alors je suis redirigé sur une page me permettant de contacter l'asbl où s'y trouvera un formulaire de contact. 
Je veux pouvoir leur envoyer un email facilement à partir du site en y mettant mon nom, prénom, adresse mail et mon message.

## Eléments présents 

* Un formulaire conprenant diverses informations

       Nom
       Prénom
       Mail
       Message

* Un bouton "envoyer"
       
       Lors de l'utilisation de ce bouton, le formulaire est envoyé à la base de donnée et à l'adresse mail de l'ASBL


## Fonctionnalitées

* Les données sont envoyer vers la base de donnée

      Les données sont envoyés via une requète XHR à la base de donnée.
      Les données envoyées sont : Le nom, prénom, l'adresse mail, message
* Les données sont envoyer par mail à l'ASBL

      Les données sont envoyé par mail avec la librairie nodemailer
      Les données envoyées sont : Le nom, prénom, l'adresse mail, message
* Les données sont vérifiées (Mail, nom, message valide)

      Les données sont vérifiées. Cela permet de détecter si : 
          - le nom, prénom sont valide (pas de numéro, carractères spéciaux), 
          - le mail a une synthaxe correcte (possède un "@", un ".", une chaine de carractère avant le @ ainsi qu'avant et après le point
          - le message n'est pas vide

* En cas d'erreur, il ne faut pas réencoder  toutes les données

       Si une erreur est présente sur un des champs, un message rouge se met à coté de celui-ci. 
       Les autres champs ne sont pas effacés. 

## Utilisation d'API 

Afin d'envoyer les données au serveur, l'utilisation de notre API est requise.
| Description  | Endpoint | Paramètre | Méthode | Réponse |
| ------------- | ------------- |  ------------- | ------------- | ------------- |
| Envoie un mail et sauvegarde dans la DB | `/mail` | mail, nom, prénom, message | POST | renvoie 'succes' ou 'error' en cas d'erreur |


## Maquette 

[Maquette page contact](https://github.com/corentinDallenogare/Projet-DevWeb-III/blob/main/Maquette%20Contact.pdf)

## Scénarios : 
[Scénarios](https://trello.com/c/KuMe4zmA/35-5ni-et-i-contact-de-lasbl)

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

## Captures 

Lorsqu'on a un cookie chargé :

![Capture quand le cookie est chargé (1)](https://zupimages.net/up/21/15/n63i.png)

![Capture quand le cookie est chargé (2)](https://zupimages.net/up/21/15/sw61.png)

Lorsqu'on a pas de cookie chargé :

![Capture quand le cookie est chargé (1)](https://zupimages.net/up/21/15/62wf.png)

![Capture quand le cookie est chargé (2)](https://zupimages.net/up/21/15/ncft.png)

