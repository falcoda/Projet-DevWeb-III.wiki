# localhost:80/panier

## Description

Il s'agit d'une requète 'POST'. Celle-ci va permettre d'obtenir le panier d'un utilisateur bien précis.

## request.body.mail

Cette requète permettre d'obtenir le mail de la personne actuellement connecté au site. 
Elle contient le mail sous ce format : {"mail":"michelt@rgrg.ege"}

## Réponse

Cette requète contient le panier d'un client sous format JSON. Voici un exemple de réponse : 

	[
		{
			"nom": "mth30",
			"nombre": 25
		},
		{
			"nom": "qscRmx2450",
			"nombre": 1
		},
		{
			"nom": "turbotop",
			"nombre": 6
		}
	]

| Champs  | Type | Description | 
| ------------- | ------------- |  ------------- | 
| nom | string | Le nom d'un matériel | 
| nombre | Number | Le nombre de fois le matériel présent dans le panier | 


# localhost:80/mail

## Description

Il s'agit d'une requète 'POST'. Celle ci permet d'envoyer un mail à l'ASBL ainsi qu'enregistrer celui-ci dans la base de donnée

## request.body

Cette requète permettre d'obtenir le nom, prénom, message ainsi que le mail de la personne voulant envoyer un message à l'asbl
Elle contient ces informations sousce format : 

     {
		nom: 'test',
		prenom: 'coda',
		mail: 'coda@mail.fr',
		commentaire: 'couocu'
	 }

| Champs  | Type | Description | 
| ------------- | ------------- |  ------------- | 
| nom | string | Le nom d'un client | 
| prénom | string | Le prénom d'un client | 
| mail | string | Le mail d'un client | 
| commentaire | string | Le message d'un client | 

## Réponse

Renvoie "success" si l'oppération s'est bien déroulée

Renvoie "isValid" si un des champs est invalide. isValid contient une string des éléments non valide.
Par exemple si le mail et le nom sont invalide, nous obtiendrons : isValid = "mail-nom"