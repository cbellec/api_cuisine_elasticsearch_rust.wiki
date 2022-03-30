# Histoire

Un jour, je regardais la télévision avec ma compagne quand soudain nos ventres ont crié famine, le problème quoi cuisiner avec les ingrédients que l'on a ? L'application a pour but de répondre à la question "mais qu'est qu'on va manger ce soir ?". 

# Description

Le produit prend la forme d'une API collaborative ou chacun peux y ajouter des recette de cuisine. cette API va communiquer avec une base de données. L'autre partie intéressante est que les utilisateurs pourront renseigné les produit qu'il ont chez eux et L’API trouvera la recette la plus pertinente. Il sera aussi possible de trier les recettes en fonction de différents critères, Végane, Végétarien etc.

# Stack technique

La base de données choisie est [ElasticSearch](https://www.elastic.co/fr/), base de données d'indexation. La technologie d'ElasticSearch est interférente, car le but de l'application est de proposer des recettes en fonction d'un pool d'ingrédients que possède l'utilisateur.