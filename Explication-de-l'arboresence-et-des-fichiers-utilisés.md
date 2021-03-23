Nous voulons utilisation une arborescence simple et pratique.

Tout d'abord nous avons le dossier "app" qui contient tout notre site web. Ensuite nous avons différents sous-dossiers. Un pour la base de donnée, un autre nommé "public" contenant tout le css, le js ainsi que les images de notre site. Pour finir nous avons un dossier "views" qui contient lui même un dossier "page" contantant les pages html de notre site au format .ejs .

Pour ce qui est des fichiers restants, "serveur.js" permet de démarrer notre serveur Node js,package.json et package-lock.json permettent de voir les modules installés sur notre serveur web ainsi que leurs versions. 

    falc_ohm/

	    | _ app/

		| _ database/

	                | _ falc_ohm.db
		| _ public/

			| _ css/
			        | _ index.css
			| _ images/
				| _ image.png
                                | _ image.png
                                | _ image.png
                    | _ js/
				| _ index.js
		| _ views/

			| _ pages/
				| _ connexion.ejs
				| _ contact.ejs
				| _ devis.ejs
				| _ accueil.ejs
                                | _ materiels.ejs
                    | _ node_modules/

	        | _ server.js
                | _ package.json
                | _ package-lock.json