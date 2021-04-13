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
** (NI et I) 8. En tant qu'utilisateur non inscrit je souhaite pouvoir voir la localisation de l'ASBL sur une carte afin de voir si elle n'est pas située trop loin.

Etant donné que je suis un potentiel futur client, quand je me rend sur l'onglet contact alors je suis redirigé sur une page me permettant de contacter l'asbl où s'y trouvera le facebook, l'instagram, l'adresse mail de l'asbl. 
Je veux également pouvoir voir la localisation de l'asbl sur une carte.

## Eléments présents 

* Les liens des différents réseaux sociaux de l'ASBL

       Facebook : https://www.facebook.com/Falcohm6TM
       Instagram : https://www.instagram.com/falcohm6tm/?hl=fr
       
* Un numéro de téléphone

       Téléphone : 0471040755

* Une carte indicant la localisation de l'ASBL

       4 rue des croix du feu 1473 glabais

## Fonctionnalitées

* Les liens des réseaux sociaux redirige directement vers ceux-ci

       Facebook : https://www.facebook.com/Falcohm6TM
       Instagram : https://www.instagram.com/falcohm6tm/?hl=fr

* La carte permet de zoomer et dézoomer sur l'adresse de l'ASBL


## Maquette 

[Maquette page contact](https://github.com/corentinDallenogare/Projet-DevWeb-III/blob/main/Maquette%20Contact.pdf)

## Scénarios : 
[Scénarios](https://trello.com/c/KuMe4zmA/35-5ni-et-i-contact-de-lasbl)
