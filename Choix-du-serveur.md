# Choix du serveur

Afin d'héberger notre serveur nous utilisons actuellement le module express de nodejs. Celui-ci apporte peu de surcouches et permet de garder des performances optimales. Il peut également être complété par de nombreuses librairies disponibles sur npm.

Ce serveur nodejs avec express est installé sur un de nos VPS. Il est donc accèssible depuis n'importe ou.


# Configuration

Voici la configuration de base de notre serveur node js

    import mysql from "mysql";
	import nodemailer from "nodemailer";
	import express from "express";
	import cors from "cors";
	import React from "react";
	
	let app = express();
	
	app.set("view engine", "ejs");
	
	app.use(express.static("public"));
	app.use(express.json());
	app.use(cors());
	app.use(function(req, res, next) {
		res.header("Access-Control-Allow-Origin", "*");
		next();
	});

* Les différents imports permettent d'inclure les packages utile au bon fonctionnement de notre application.
* app.set() permet de définir l'extension de nos fichiers 
* app.use() permet de rajouer différentes fonctionnalitées à notre serveur