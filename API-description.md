# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: The CookBook API exposes several endpoints for different functionalities to find and manage recipes. 

Recipes will be categorized based on cuisines and ingredients. Registered creators can add and update recipes while anyone can find recipes based on cuisines, keywords, authors and lists of ingredients. Users can also rate recipes and add reviews. Videos and images of preparation for each recipe can also be retrieved along with nutritional facts about the dish. The users will also be able to adjust the portion sizes of the recipes.

This API can be used in a supermarket or shopping application to generate recipes based on the selected items of a customers shopping cart. This API can also be integrated to a restaurant or cafeteria application. This can also be integrated into a meal planner app to search for ingredients, recommendations for recipes and personalized meal plans based on nutritional needs.

The basic architecture of the API and its integration is given below:

<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Architecture.jpeg"></img>

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: The Cookbook API is designed to facilitate the management of recipes, users, and their interactions. Here’s a breakdown of the main concepts and their relationships:

- API allows users to register with CookBok. User profiles contain basic information such as username, email, password (hashed) and preferences (favorite recipes and ingredients). Registered users can create and update recipes as well as review existing recipes. Also, users can search for recipes by ingredients or keywords. Moreover, guest users are allowed to view, search and review recipes.
- Endpoints for “recipes” facilitate uses to create, search and view list of recipes. Recipes are created by registered users and one user can create 0 or many recipes. Recipes can only be created and updated by registered users. contain title, description, ingredients, preparation steps, servings and recipe author. Recipes able to view by categories. Usres can retrieves recipes based on provided ingredients. Recipe response includes video instructions as well. 
- Users can get recipe details according to input serving details. This endpoint facilitates users to input desired serving sizes and recalculate default ingredient measures. This contains default serving details and calculated serving details.
- Using reviews endpoints users can provide feedback to recipes. Feedback includes ratings (1 to 5 start) and comments. Recipes may have 0 or more feedback from users. One review belongs to one user and for a specific recipe.
- The “ingredient” endpoint represents single recipe details. It contains name, description and benefits of it. One ingredient is linked to one or many recipes. Ingredients are used for “recipe search by ingredients”.
- There is a public API exposed for integrations. This allows third parties to get recipes by providing a set of ingredients. The response contains recipes that match the provided ingredients. This endpoint suitable for supermarkets, food delivery apps, etc…

Relations among concepts is given below:

<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Concept_Relationships_Diagram.jpg"></img>

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: This API can be used in several integrations. Here are some examples:

1. One client can be a shopping application that calls this service to get recipes based on items or ingredients in a shopping cart. The service will respond with suggestions for dishes with additional ingredients that can be bought if needed.

2. This API can also be integrated into a Meal Planner application to suggest recipes based on a users dietary restrictions and nutritional requirements. The request will contain a list of intolerances and/or required nutrition and calorie count (eg: Low Carb, Keto, Protein heavy)

3. It can also be used in a food delivery application that sends a request with the name of the dish to see the ingredients it is made of.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: The example API corresponding to our Cookbook idea is the Spoonacular API. This is Nutrition, Recipe and Food API that have a database upto 300K recipes and 80K food products. It is developed with the purpose of understanding the relationship between ingredients, nutrition, allergens that can be seen in a recipe.

The Spoonacular API provides endpoints for searching recipes, ingredients and food products with nutritional information. It is a RESTful API with JSON responses returned. Authentication step is handled via API keys included to ensure security. Some of the key endpoints users can fetch data are food search, recipe search, compute ingredient quantities etc. The API uses standard HTTP response codes to indicate success or failure with detailed error massages provided in JSON format.

The API can be classified as a CRUD REST since it does both searching and retrieving data. Also adding new recipes is also using POST commands is possible where a CREATE operation (CRUD command) will execute in the database to add the new record. 

An example client that can benifit from this API is a meal planner. A meal planner app can use this API to search for ingredients, recommendations for recipes and personalized meal plans.



---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

:pencil2: Used "Grammarly" and "quillbot" for the correction of the grammar.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Writing Overview and diagrams|Amanda|2h| 
|Main concepts and API uses|Shehan|2h| 
|Related Work|Hans|2h| 
|Team meeting| All|3h| 
|||| 