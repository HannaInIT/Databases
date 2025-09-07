# Prep exercise week 3

---

### 1. Was your database already in 2NF / 3 NF?

My original database was partially normalized. Each table had a primary key, and linking tables used foreign keys. However, the `Recipes` table stored `ingredients_list` and `steps_list` as comma-separated text, which is not atomic and breaks 1NF. Because of this, the database was not fully in 2NF or 3NF.

### 2. What changes did you have to do to normalize your database?

To normalize the database, I needed to do next steps:

- Remove the comma-separated `ingredients_list` and `steps_list` columns from the `Recipes` table.
- Create join tables to link recipes to ingredients and steps by their IDs.

#### Before (last week’s tables)

```sql
CREATE TABLE Recipes(
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  ingredients_list TEXT NOT NULL,
  steps_list TEXT NOT NULL
);

CREATE TABLE Ingredients(
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL
);

CREATE TABLE Steps(
  id SERIAL PRIMARY KEY,
  description TEXT NOT NULL
);
```

#### After (this week’s tables)

```sql
CREATE TABLE Recipes(
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL
);

CREATE TABLE Ingredients(
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL
);

CREATE TABLE Steps(
  id SERIAL PRIMARY KEY,
  description TEXT NOT NULL
);

CREATE TABLE RecipeIngredients(
  recipe_id INTEGER REFERENCES Recipes(id),
  ingredient_id INTEGER REFERENCES Ingredients(id),
  PRIMARY KEY (recipe_id, ingredient_id)
);

CREATE TABLE RecipeSteps(
  recipe_id INTEGER REFERENCES Recipes(id),
  step_id INTEGER REFERENCES Steps(id),
  step_order INTEGER NOT NULL,
  PRIMARY KEY (recipe_id, step_id)
);
```

Now, each recipe can be linked to its ingredients and steps with join tables help and all columns are atomic.

### 3. If you want to add thousands of recipes to your database, what challenges do you foresee?

If I want to add thousands of recipes to my database, I can have such challenges:

- **Performance:** more data means slower queries if not indexed properly;
- **Data consistency:** normalization helps avoid duplication, but requires more joins in queries;
- **Complexity of queries:** retrieving a full recipe with all its ingredients and steps now requires multiple joins.

Normalization improves data integrity and reduces redundancy, but can make queries more complex. For large-scale applications, careful indexing and possibly denormalization for read-heavy workloads may be needed.