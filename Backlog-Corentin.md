## User storie personelle

**(NI et I) En tant qu'utilisateur je souhaite pouvoir contacter l'ASBL facilement afin de pouvoir poser d'éventuelles questions.**

Etant donné que je suis un potentiel futur client, quand je me rend sur l'onglet contact alors je suis redirigé sur une page me permettant de contacter l'asbl où s'y trouvera le facebook, l'instagram, l'adresse mail de l'asbl. 
Je veux également pouvoir leur envoyer un email facilement à partir du site en y mettant mon nom, prénom, adresse mail et mon message.

## Eléments présents 

* Un formulaire conprenant diverses informations
* Les liens des différents réseaux sociaux de l'ASBL
* Un numéro de téléphone
* Un bouton "envoyer"

## Fonctionnalitées

* Les données sont envoyer vers la base de donnée
* Les données sont envoyer par mail à l'ASBL
* Les données sont correctes
* Les données sont vérifiées (Mail, nom, message valide)
* Les liens des réseaux sociaux redirige directement vers ceux-ci
* En cas d'erreur, il ne faut pas réencoder  toutes les données

## Utilisation d'API 

Afin d'envoyer les données au serveur, l'utilisation de notre API est requise.
| Description  | Endpoint | Paramètre | Méthode | Réponse |
| ------------- | ------------- |  ------------- | ------------- | ------------- |
| Envoie un mail et sauvegarde dans la DB | `/send-mail` |  | POST | renvoie 'succes' ou 'error' en cas d'erreur |
