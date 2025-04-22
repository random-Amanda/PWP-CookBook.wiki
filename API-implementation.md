# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|ReviewCollection      |    api/recipes/<recipe:recipe>/reviews/         |       Address of all Reviews of a given recipe               |       POST               |         YES    |
|ReviewItem       |        api/reviews/<review:review>/      |       Address of a single review               |          DELETE            |         YES    |
|UserCollection       |        api/users/      |              Address of all users        |          POST &nbsp;&nbsp;  GET            |     YES        |
|UserItem       |        api/users/<user:user>/     |           Address of a given user           |          GET &nbsp;&nbsp;  PUT &nbsp;&nbsp;  DELETE            |         YES    |
|IngredientCollection       |        api/ingredients/      |       Address of all ingredients               |          GET  &nbsp;&nbsp; POST            |        YES     |
|IngredientItem       |        api/ingredients/<ingredient:ingredient>/      |          Address of a given ingredient            |    GET &nbsp;&nbsp;  PUT &nbsp;&nbsp;  DELETE                  |     YES        |
|RecipeCollection       |        api/recipes/      |          Address of all recipes            |             POST &nbsp;&nbsp;  GET          |        YES     |
|RecipeItem       |        api/recipes/<recipe:recipe>      |         Address of a given recipe             |       GET  &nbsp;&nbsp; PUT               |       YES      |
|RecipeIngredientQtyCollection       |        api/recipes/<recipe:recipe>/ingredients/      |      Address of all ingredients of a given recipe             |        POST  &nbsp;&nbsp;  GET              |       YES      |
|RecipeIngredientQtyItem       |        api/recipes/<recipe:recipe>/ingredients/<ingredient:ingredient>/      |     Address of a given ingredient in a given recipe                 |        GET &nbsp;&nbsp;  PUT &nbsp;&nbsp;  DELETE               |         YES    |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

### ADDRESSABILITY
Every resource has a unique URL that clients can use to access it without relying on complex server state. URL convertors are used to extract dynamic values from URLs. For example:
<ul>
	<li>api/recipes/ - Accesses a collection of all recipes</li>
	<li>api/recipes/<'recipeId'>/ - Accesses a single recipe item corresponding to the passed recipe Id</li>
	<li>api/recipes/<'recipeId;>/ingredients/ - Accesses a collection of all ingredients of a single recipe item corresponding to the passed recipe Id</li>
	<li>api/recipes/<'recipeId'>/ingredients/<'ingredientId'>/ - Accesses a single ingredient item of single recipe corresponding to the passed recipe Id and ingredient Id</li>
</ul>

### UNIFORM INTERFACE
#### Standard HTTP methods are used and resources are represented in standard JSON format:
<ul>
	<li>GET → Retrieve a resource</li>
		<ul>
			<li> Example: READ user by username <strong>/api/users/user3</strong></li>
		</ul>
	<li>POST → Create a new resource</li>
		<ul>
			<li> Example: CREAT a new recipe with a JSON body <strong>/api/recipes/</strong></li>
			<li>{
    "user_id": 2,
    "title": "Recipe 5",
    "description": "Description 5",
    "steps": "{'step1': 'step 1', 'step2': 'step 2'}",
    "preparation_time": "30 mins",
    "cooking_time": "45 mins",
    "serving": 3
}</li>
		</ul>
	<li>PUT → Update an existing resource</li>
		<ul>
			<li> Example: UPDATE a given ingredient with a JSON body <strong>api/ingredients/Ingredient 1</strong></li>
			<li>{
    "name": "chili",
    "description": "Chili peppers exhibit a range of heat and flavors. each offering its own taste and heat level."
}</li>
		</ul>
	<li>DELETE → Remove a resource</li>
		<ul>
			<li> Example: DELETE a review by review ID <strong>/api/reviews/1</strong></li>
		</ul>
</ul>

#### Standard status codes are used:
<ul>
			<li>200 - OK</li>	
			<li>415 - Unsupported media type</li>		
			<li>400 - Invalid JSON document</li>				
			<li>409 - Integrity Error</li>	
		</ul>

### Statelessness
Each request from a client to the server contains all the necessary information to process the request. The server does not remember previous requests and processes each one independently. No client state is maintained.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

## URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

### :white_check_mark: Pros of using URL Convertors
<ul>
	<li>Extract dynamic values from URLs (e.g., recipeId, username etc.).</li>
	<li>Improve URL readability and maintainability.</li>
	<li>Reduce the need for manual parsing inside views.</li>
	<li>making routing cleaner and more structured.</li>
</ul>

### :x: Cons of using URL Convertors
<ul>
	<li>Unexpected input formats might be rejected even when they are valid.</li>
	<li>May add complexity, requiring extra maintenance and documentation.</li>
	<li>In performance-sensitive applications, overly complex converters might slightly impact request processing time.</li>
</ul>

Given below is a run through of all URL parameters in the API and what property is used for converting:

|  Convertor       | Parameter | Property | 
|:-------------------: |:------------:|:--------------------:|
|ReviewConverter      |   api/reviews/review:review/    |       review_id             | 
|UserConverter      |   api/users/user:user/       |       username             | 
|IngredientConverter      |  api/ingredients/ingredient:ingredient/<br>api/recipes/recipe:recipe/ingredients/ingredient:ingredient/      |       name             | 
|RecipeConverter      |   api/recipes/recipe:recipe<br>api/recipes/recipe:recipe/reviews/<br>api/recipes/recipe:recipe/ingredients/<br>api/recipes/recipe:recipe/ingredients/ingredient:ingredient/     |       recipe_id             | 


---

## Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: JSON schema validations are defined in the models:
### User

```
def get_schema():
        """
        Get the JSON schema for the user model.
        """
        return {
            "type": "object",
            "properties": {
                "email": {"type": "string"},
                "username": {"type": "string"},
                "password": {"type": "string"}
            },
            "required": ["email", "username", "password"]
        }
```

### Recipe

```
def get_schema():
        """
        Get the JSON schema for the recipe model.
        """
        return {
            "type": "object",
            "properties": {
                "user_id": {"type": "integer"},
                "title": {"type": "string"},
                "description": {"type": "string"},
                "steps": {"type": "string"},
                "preparation_time": {"type": "string"},
                "cooking_time": {"type": "string"},
                "serving": {"type": "integer"}
            },
            "required": ["title", "steps", "preparation_time", "cooking_time", "serving"]
        }
```
### Review

```
def get_schema():
        """
        Get the JSON schema for the review model.
        """
        return {
            "type": "object",
            "properties": {
                "user_id": {"type": "integer"},
                "recipe_id": {"type": "integer"},
                "rating": {"type": "integer"},
                "feedback": {"type": "string"}
            },
            "required": ["rating"]
        }
```

### Ingredient

```
def get_schema():
        """
        Get the JSON schema for the ingredient model.
        """
        return {
            "type": "object",
            "properties": {
                "name": {"type": "string"},
                "description": {"type": "string"}
            },
            "required": ["name"]
        }
```

These validations are called in all PUT and POST funstions of each Recource. The purpose of these validations are to maintain consistency.

example:

```
def put(self, recipe):
        if not request.is_json:
            body = { 
                "error": {
                    "title": "Unsupported media type",
                    "description": "Requests must be JSON"
                }
            }
            return Response(json.dumps(body), status=415, mimetype="application/json")
        
        try:
            validate(request.json, Recipe.get_schema())
        except ValidationError as e:
            body = {
                "error": {
                    "title": "Invalid JSON document",
                    "description": str(e)
                }
            }
            return Response(json.dumps(body), status=400, mimetype="application/json")
```


---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: We used the Simple Caching type that caches data in the memory. This is because the current implementation does not cache a lot of resources.
 #### Recipe API

 The Get method of the recipe API is cached because it is used  constantly and is a taxing function that also fetches reviews and ingredients.

Revipes are cached for 10 hours as we do not ecpect them to be updated freaquently. Other resources are not cached in the current implementation because they are not fetched as frequently.

#### Manual Cache Clearing

Manual cache clearing happens in the following instances:

1. After a Review is added or removed
	- The PUT and DELETE methods of the Review API
2. After an Ingredient is created updated or removed
	- The PUT, POST, DELETE methods of the Ingredient API
3. After creating or updating a Recipe
	- The PUT and POST methods of the Recipe API

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: The Authentication is done by using an API key.
The key is generated when the application is created and hashed using the "bcrypt" library. It is then persisted to the DB.

Every resource requires authentication vis the "API-Key" in all request headers. This is because none of the endpoints are exposed publicly.

---

## Use of AI

---

:pencil: Copilot suggestions were used in some of the implementation. The project structuring has been done with refering to the [pwp-sensorhub-ex-2](https://github.com/UniOulu-Ubicomp-Programming-Courses/pwp-senshorhub-ex-2) project.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Review & Ingredient API resources, Converters and PyLint with code restructuring|Shehan|8h| 
|User & Recipe API resources, Converters and PyLint|Hans|7h| 
|Ingredient Qty API resource and Wiki writing|Amanda|7h| 
|Team discussions (fine-tuning and finalizing)|All|8h| 


