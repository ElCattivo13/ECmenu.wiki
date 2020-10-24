- A recipe is stored in a head-position-structure. Each position references to an ingredient.
- Ingredients are stored with the amount, e.g. "1kg sugar". A recipe position defines how much is actually needed in the recipe, e.g. factor = 0.1 corresponds to 100g of sugar.
- Recipes can be tagged, e.g. "lunch", "vegetarian", "simple". It should be possible to filter recipes by tag.
- For each recipe an arbitrary number of images can be attached.
- A recipe defines how many portions there are.
- The menu is stored on a per day base. It also defines the number of portions.
- Each day several breakfast, lunch and dinner recipes can be saved in a menu.


Table INGREDIENT
- OID: bigint (PK)
- NAME: char(255)
- AMOUNT: integer
- UNIT: char(10)
- KCAL: integer 

Table RECIPE_KOP
- OID: bigint (PK)
- NAME: char(255)
- PREP_TIME: integer
- PORTIONS: integer
- LAST_EATEN: date
- HOW_TO: text

Table RECIPE_POS
- OID: bigint (PK)
- OID_KOP: bigint (FK)
- OID_INGREDIENT: bigint (FK)
- FACTOR: double precision
- ORDER: integer

Table IMAGE
- OID: bigint (PK)
- OID_RECIPE_KOP: bigint (FK)
- IMAGE: bytea

Table TAG
- OID: bigint (PK)
- NAME: char(255)

Table RECIPE_TAG_ZUO
- OID_RECIPE_KOP: bigint (FK)
- OID_TAG: bigint (FK)

Table MENU
- OID: bigint (PK)
- DATE: date
- PORTIONS: integer

Table BREAKFAST
- OID_MENU: bigint (FK)
- OID_RECIPE: bigint (FK)

Table LUNCH
- OID_MENU: bigint (FK)
- OID_RECIPE: bigint (FK)

Table DINNER
- OID_MENU: bigint (FK)
- OID_RECIPE: bigint (FK)