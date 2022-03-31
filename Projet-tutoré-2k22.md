# Histoire

Il était aux environs de 20 h 30, ma compagne et moi-même étions tranquillement installés dans notre magnifique canapé (trop petit et inconfortable), totalement absorbés par l'écran de télévision. Les images d'un film d'action défilaient devant nos yeux quand soudainement, un grondement sourd et terrifiant résonna dans toute la pièce, synonyme d'une terrible nouvelle : nous avions faim ! Nous partîmes donc en quête de nourriture. Après un rapide inventaire de nos denrées alimentaires, l'éternelle question fût posée... Qu'allions-nous manger ?
Cet évènement fit germer l'idée d'une application qui permettrait de trouver une recette de cuisine en fonction des aliments possédés.

# Description

Le produit prend la forme d'une API collaborative où chacun peut y ajouter des recettes de cuisine. Cette API va communiquer avec une base de données. L'autre partie intéressante est que les utilisateurs pourront renseigner les produits qu'ils ont chez eux et L’API trouvera la recette la plus pertinente. Il sera aussi possible de trier les recettes en fonction de différents critères, Végan, Végétarien etc.

# Stack technique

La base de données choisie est [ElasticSearch](https://www.elastic.co/fr/), base de données d'indexation. La technologie d'ElasticSearch est interésente, car le but de l'application est de proposer des recettes en fonction d'un pool d'ingrédients que possède l'utilisateur.

- L'API serait développé en Rust sequi me premettre de découvir se langage d'avenir
- Les données de sortie de la base de données sera au format json