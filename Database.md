# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: 
**Tables**

**1. User**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|user_id|int|AUTO_INCREMENT|Unique Identifier for User|NOT NULL UNIQUE| Primary Key|
|type|varchar|15 characters|The type of user (Guest/Registered/Admin)|NOT NULL|| 
|email|varchar|200 characters|The email address of user|NOT NULL UNIQUE|| 
|username|varchar|100 characters|Displayed username of the user|NOT NULL|| 
|password|varchar|500 characters|Password of the user|NOT NULL||  
|created_timestamp|DateTime|YYYY-MM-DD HH:MI:SS|Timestamp of when the user was created|NOT NULL||  
|updated_timestamp|DateTime|YYYY-MM-DD HH:MI:SS|Timestamp of when the user was updated||| 

**2. Recipe**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|recipe_id|int|AUTO_INCREMENT|Unique Identifier for the Recipe|NOT NULL UNIQUE| Primary Key|
|user_id|int||Unique Identifier of the user that wrote this recipe|NOT NULL| Foreign Key (user.user_id)|
|title|varchar|255 characters|Title of the recipe|NOT NULL|| 
|description|text||JSON object with the description of the recipe|NOT NULL|| 
|steps|text||JSON object with all the steps of the recipe|NOT NULL|| 
|preperation_time|varchar|200 characters|Preperation time of the recipe|NOT NULL||
|cooking_time|varchar|200 characters|Cooking time of the recipe|NOT NULL|| 
|serving|int||Portion size / servings of the recipe|NOT NULL|| 
|approver_id|int||User ID of the user that approved this recipe||| 
|status|varchar|17 characters|Status of the recipe (draft/published/awaiting_approval)|NOT NULL|| 
|created_timestamp|DateTime|YYYY-MM-DD HH:MI:SS|Timestamp of when the recipe was created|NOT NULL||  
|updated_timestamp|DateTime|YYYY-MM-DD HH:MI:SS|Timestamp of when the recipe was updated||| 

**3. Review**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|review_id|int|AUTO_INCREMENT|Unique Identifier for Review|NOT NULL UNIQUE| Primary Key|
|user_id|int||Unique Identifier of the user that wrote this review|NOT NULL| Foreign Key (user.user_id)|
|recipe_id|int||Unique Identifier of which recipe this review is added to|NOT NULL| Foreign Key (recipe.recipe_id)|
|rating|int|1-10|Rating given to the recipe from 10 stars|NOT NULL|| 
|feedback|text||Feedback on the recipe (optional)|||  
|created_timestamp|DateTime|YYYY-MM-DD HH:MI:SS|Timestamp of when the review was created|NOT NULL||  
|updated_timestamp|DateTime|YYYY-MM-DD HH:MI:SS|Timestamp of when the review was updated||| 

**4. Ingredient**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|ingredient_id|int|AUTO_INCREMENT|Unique Identifier for the Ingredient|NOT NULL UNIQUE| Primary Key|
|name|varchar|255 characters|Name of the ingredient|NOT NULL|| 
|description|text||JSON object with the description of the ingredient|NOT NULL||  
|approver_id|int||User ID of the user that approved this ingredient|| 
|created_timestamp|DateTime|YYYY-MM-DD HH:MI:SS|Timestamp of when the ingredient was created|NOT NULL||  
|updated_timestamp|DateTime|YYYY-MM-DD HH:MI:SS|Timestamp of when the ingredient was updated||| 

**5. Nutrition**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|nutrition_id|int|AUTO_INCREMENT|Unique Identifier for the Nutrition|NOT NULL UNIQUE| Primary Key|
|name|varchar|255 characters|Name of the Nutrition|NOT NULL|| 
|benifits|text||JSON object with the benifits of the Nutrition|NOT NULL||  
|approver_id|int||User ID of the user that approved this Nutrition|| 
|created_timestamp|DateTime|YYYY-MM-DD HH:MI:SS|Timestamp of when the Nutrition was created|NOT NULL||  
|updated_timestamp|DateTime|YYYY-MM-DD HH:MI:SS|Timestamp of when the Nutrition was updated||| 

**6. Cuisine**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|cuisine_id|int|AUTO_INCREMENT|Unique Identifier for the Cuisine|NOT NULL UNIQUE| Primary Key|
|name|varchar|255 characters|Name of the Cuisine|NOT NULL|| 
|description|text||JSON object with the description of the Cuisine|NOT NULL||  
|approver_id|int||User ID of the user that approved this Cuisine|| 
|created_timestamp|DateTime|YYYY-MM-DD HH:MI:SS|Timestamp of when the Cuisine was created|NOT NULL||  
|updated_timestamp|DateTime|YYYY-MM-DD HH:MI:SS|Timestamp of when the Cuisine was updated||| 

**7. RecipeIngredientQty**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|qty_id|int|AUTO_INCREMENT|Unique Identifier for the quantity|NOT NULL UNIQUE| Primary Key|
|recipe_id|int||Unique Identifier of which recipe this ingredient is added to|NOT NULL| Foreign Key (recipe.recipe_id)|
|ingredient_id|int||Unique Identifier of the ingredient that this quantity is for|NOT NULL| Foreign Key (user.user_id)|
|qty|float|1-10|Quantity of the given ingredient used in the given recipe|NOT NULL|| 
|metric|varchar|20 characters|Measuring metric of the ingredient|NOT NULL|| 

**8. RecipeCuisine**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|AUTO_INCREMENT|Unique Identifier for the record|NOT NULL UNIQUE| Primary Key|
|recipe_id|int||Unique Identifier of which recipe is of this cuisine|NOT NULL| Foreign Key (recipe.recipe_id)|
|cuisine_id|int||Unique Identifier of which cuisine this recipe falls into|NOT NULL| Foreign Key (cuisine.cuisine_id)|

**9. RecipeNutrition**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|AUTO_INCREMENT|Unique Identifier for the record|NOT NULL UNIQUE| Primary Key|
|recipe_id|int||Unique Identifier of which recipe has this nutrition|NOT NULL| Foreign Key (recipe.recipe_id)|
|nutrition_id|int||Unique Identifier of which nutrition is in this |NOT NULL| Foreign Key (nutrition.nutrition_id)|

**10. Image**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|image_id|int|AUTO_INCREMENT|Unique Identifier for the record|NOT NULL UNIQUE| Primary Key|
|link|text||Link containing the image|NOT NULL||

**11. Video**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|video_id|int|AUTO_INCREMENT|Unique Identifier for the record|NOT NULL UNIQUE| Primary Key|
|link|text||Link containing the Video|NOT NULL|| 

:pencil2: 
Database diagram

<img src="uploads/diagrams/pwp-db-updated.png"></img>

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

:pencil2: Used "Grammarly" and "quillbot" for the correction of the grammar.
Also AI to search for different fields to add for our considered tables.

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Team discussions|All|5h| 
|Database design diagram|Hans|3h| 
|Implementation codes|Shehan|4h| 
|Wiki writing|Amanda|3h| 
|||| 