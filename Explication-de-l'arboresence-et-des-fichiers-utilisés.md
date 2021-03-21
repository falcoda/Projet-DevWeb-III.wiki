Nous voulons utilisation une arborescence simple et pratique qui divise la partie frontend et backend.
Dans les sous-dossier frontend et backend nous auront d'autres sous fichier avec la séparation des parties js, html, db , jpeg , ...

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