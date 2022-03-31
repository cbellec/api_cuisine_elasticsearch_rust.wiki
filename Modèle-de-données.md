## Description
Pour la base de données, je suis parti sur le modèle de données suivant :
- un titre pour pouvoir nommer la recette
- une liste d'ingrédients qui contiendra le nom et la quantité nécessaire
- une liste d'étapes en String

## Exemple 
```json
{
  "titre" : "Crêpes : la meilleure recette rapide",
  "ingredient" : [
    {"name": "Farine", "quantité": "250 g"},
    {"name": "Oeuf", "quantité": "4"},
    {"name": "Lait", "quantité": "1/2 litre"},
    {"name": "Sel", "quantité": "1 pincée"},
    {"name": "Sucre", "quantité": "2 c à s"},
    {"name": "Beurre fondu", "quantité": "50 g"}
  ],
  "etape": [
    "Mettez la farine dans un saladier avec le sel et le sucre.",
    "Commencez à mélanger doucement. Quand le mélange devient épais, ajoutez le lait froid petit à petit.",
    "Quand tout le lait est mélangé, la pâte doit être assez fluide. Si elle vous paraît trop épaisse, rajoutez un peu de lait. Ajoutez ensuite le beurre fondu refroidi, mélangez bien.",
    "Faites cuire les crêpes dans une poêle chaude (par précaution légèrement huilée si votre poêle à crêpes n'est pas anti-adhésive). Versez une petite louche de pâte dans la poêle, faites un mouvement de rotation pour répartir la pâte sur toute la surface. Posez sur le feu et quand le tour de la crêpe se colore en roux clair, il est temps de la retourner.",
    "Laissez cuire environ une minute de ce côté et la crêpe est prête."
  ]
}
```