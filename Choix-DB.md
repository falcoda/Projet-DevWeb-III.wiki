# BASE DE DONNÉES

## Choix de la DB
Nous avions plusieurs idées concernant la technologie à utiliser pour notre base de donnée. Finalement, nous nous sommes penchés pour PostgreSQL et ceci pour plusieurs raisons. L'une des raisons principales est que elle est très simple à installée, chose que l'on est pas arrivée à faire avec MySQL.

## Avantages et inconvénients

| **Avantages**  | **Inconvénients** |
| ------------- | ------------- |
| C'est Open Source la plus avancée du monde | Moins rapide que mySQL puisque ce dernier est rapide pour le charges de travail pour den lecture  |
| Documentation est facile à trouver  | Aucun du groupe n'est familier avec. |
| Possède plusieurs fonctionnalités tels que extensible et conforme au norme  | Étant crée pour des environnements avec des gros volumes de donnée, il peut sembler plus lent.  |
| Compatibilité avec plusieurs languages tel que Pyhton, PHP... |Moins populaire mySQL  |
| pgAdmin qui est un outil graphique avec lequel on peut gérer notre base de donnée  | |
| Gère bien la concurrence, ce qui veut qu'il protège l'intégrité des données au niveau des transactions  | |
| Il utilise le language standard SQL | |
| Utilisé par des entreprises telles que **Apple** , **Facebook**, **...**||

## Alternatives

Actuellement, il existe un grand nombre d'alternative à PostgreSQL paris lesquels on retrouve MariaDB et MySQL.

### MySQL
> Cette base de donnée est l'élection la plus courant puisqu'il s'agit pratiquement d'un standard dans la plupart des configurations de serveur.
<details>

| **Avantages**  | **Inconvénients** |
| ------------- | ------------- |
| Très rapide. | Il est sécurisé mais moins que PostgreSQL. |
| Facile à utiliser. | L'installation nous à sembler assez compliqué. |
| MySQL tourne sur divers systèmes tels que Windows, Linux, OS... |  |
| Beaucoup de documentation||

</details>

### MariaDB
> Cette base de donnée a été développé pour être aussi compatible que possible avec MySQL tout en remplaçant plusieurs composants.
<details>

| **Avantages**  | **Inconvénients** |
| ------------- | ------------- |
| C'est Open Source | Il est sécurisé mais moins que PostgreSQL. |
| Hautement compatible avec MySQL | Aucun membre du groupe n'a travaillé avec. |
| MariaDB tourne sur divers systèmes tels que Windows, Linux, OS... |  |
| Compatible avec Python entre autres.|

</details>