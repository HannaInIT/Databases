# NoSQL answers Recipe Database

### 1. What are the collections?
Collections - are groups of MongoDB document, they are analogous to tables in relational databases.


### 2. What information will you embed in a document and which will you store normalised?

Embedded in each recipe document. These are stored inside the recipe document itself because they are tightly related and usually fetched together:
1. Ingredients – embedded as an array of objects, because they are specific to each recipe in practice, and we usually need them together with the recipe:
   
```
ingredients: [
  { name: "Avocado" },
  { name: "Mixed vegetables" },
  ...
]
```
1. Steps – embedded as an array with order field. Steps are stronlgy connected with the recipe; fetching a recipe usually requires all its steps.
   
```
steps: [
  { order: 1, description: "Chop vegetables" },
  { order: 2, description: "Mix with avocado" },
  ...
]
```

1. Categories - embedded as a simple array of string, because they are lightweight, and embedding them avoids extra queries. For small and mostly static data like this, embedding is convenient.
```
categories: ["Salads", "Healthy"]

```

And candidates for normalized collections:

Normalization in NoSQL is done when data is shared across many documents or updated independently:
1. Ingredients as a separate collection.
If multiple recipes share the same ingredients, I can store Ingredients separately with _id and reference them in recipes:
```
recipeIngredients: [{ ingredientId: ObjectId("..."), quantity: "2 cups" }]
```
2. Categories as a separate collection:
If categories have more metadata (e.g., description, image), it is possible to normalize them:
```
recipeCategories: [{ categoryId: ObjectId("...") }]
```
3. Steps as a separate collection. Can be useful if it is nessesray to reuse steps across multiple recipes.


## Discussion

## 1. What made you decide when to embed information? What assumptions did you make?
I decided to embed information when it was tightly connected to a recipe and almost always needed together. For example:
- ingredients and steps are unique to each recipe, so embedding keeps all relevant information in one document and makes it easy to fetch;
- categories (tags like "Salads" or "Healthy") are small and simple, so embedding them as an array is convenient.

Assumptions I made:
- data is mostly read together, so embedding improves retrieval speed;
- ingredients and steps are rarely reused across recipes, so normalization isn’t necessary;
- document sizes are small enough to fit in MongoDB;
- updates are infrequent, so embedding won’t cause duplication or cause issues.

## 2. If you were given PostgreSQL and MongoDB as choices to build the recipe's database at the beginning, which one would you choose and why?
I personally would choose PostgreSQL, because:
- I have more experience with SQL, which would make development faster and less error-prone;
- structured data - recipes have ingredients, steps, and categories that can benefit from normalized tables, foreign keys, and constraints to maintain consistency;
- if the recipes database will grow with new features (e.g., user ratings, comments, or shared steps across recipes), relational structure in PostgreSQL can make these extensions easier to manage.