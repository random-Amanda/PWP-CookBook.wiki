# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you can either

* Include an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.
* Deploy your web api in a production environment, as explained in Exercise 3

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Deploy an API in a production environment </li>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 26 points)</strong>
</summary>

<bloquote>
You can get a maximum of 26 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
:pencil2: *Write here your application description*

---
CookBookApp client is an interactive terminal-based application that allows users to explore, manage, and interact with a comprehensive collection of recipes. It connects to a RESTful backend API to retrieve recipe data, manage user interactions, and enable real-time updates. This text-based interface provides a responsive experience and simple navigation. Users can browse recipes, add reviews, and even adjust servings as they see fit, all from within a streamlined command-line interface.

The main goals of CookBookApp are:

- To deliver a lightweight and responsive cooking assistant through an interactive terminal interface.

- To offer a community-driven platform for recipe creation, feedback, and maintain a database for various recipes.

The key features in the application are view recipes with details on preparation steps, ingredients, reviews all at once, dynamically scale recipe ingredients based on the desired number of servings, view community feedback or submit your own ratings and reviews directly from the terminal.


### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---


:pencil2: *Draw your diagram here including a discussion of use cases*

<img src="uploads\diagrams\cookbook_usecase_diagram.png"></img>

The use case diagram outlines the primary functionalities and interactions available in the CookBookApp ecosystem. It distinguishes between two types of actors (User and System User) and groups functionalities under three main management modules: User Management, Ingredient Management, and Recipe Management. Additional administrative features are assigned to the System User.




## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://www.hostinger.com/tutorials/best-wireframing-tools">https://www.hostinger.com/tutorials/best-wireframing-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

The TUI Layout of the client is as follows:

1. First the user is directed to the Main Menu with 3 main options

<img src="uploads\diagrams\tui_main_menu.png"></img>

2. The Recipe Management menu displays the list of all recipes and controls

<img src="uploads\diagrams\recipe_management.png"></img>

3. Each Recipe has it's own controls

<img src="uploads\diagrams\recipe.png"></img>

4. From here the user can access the Recipe Ingredient Menu

<img src="uploads\diagrams\recipe_ingredients.png"></img>

5. Each Recipe Ingredient has it's own controls

<img src="uploads\diagrams\recipe_ingredient.png"></img>

6. The Ingredient Management menu can be accessed through the Main menu

<img src="uploads\diagrams\ingredient_maintenance.png"></img>

7. The User Management menu can also be accessed through the Main menu

<img src="uploads\diagrams\user_management.png"></img>
---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

<img src="uploads\diagrams\screen_workflow_diagram.png"></img>

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: The Client Implementation can be found here: https://github.com/random-Amanda/PWP-CookBook-Client

---

# Web API production deployment

**NOTE: This section might have significant changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**

Please, note that if you are creating an auxiliary service, you do not need to complete this task. 


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

:pencil2: *Add your diagram here*

<img src="uploads\diagrams\pwp_cookbook_architecture_diagram.png"></img>
---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

|**Component** | **Role / Functionality**|**Necessity / Alternatives**|
|----------- |-----------------------|--------------------------|
| User	| End user accessing the application.  Interacts with the application via a client app or API client (Postman)	| **Necessity:** Essential for testing and using the application.	|
| Docker Hub	| Container registry service for storing and managing Docker container images.	| **Necessity:** Securely stores container images. <br> **Alternatives:** Oracle Container Registry, Amazon ECR, GitHub Container Registry.
| OCI Load Balancer	| Distributes incoming traffic to the appropriate service in the Kubernetes cluster. Routes requests , performs health checks and Scalability.	| **Necessity:** Ensures high availability and reliability by distributing traffic and managing backend service health. <br> **Alternatives:**  NodePort Service, Ingress Controller	|
| Kubernetes Cluster (OKE)	 | Manages containerized applications across a cluster. Orchestrates deployment, scaling and management of containerized applications.	| **Necessity:** Provides scalability and automates container management. <br> **Alternatives:** Docker Swarm |
| Node Pool	| Contains the worker nodes that run application pods. Provides the compute resources needed for running containers. | **Necessity:** Essential for hosting the application and its components. <br> **Alternatives:**  Standalone VMs, Managed Kubernetes Services (Other cloud providers offer similar services like AWS (EKS) or GCP (GKE) .) |
| Pod	| Encapsulating one or more containers and the smallest deployable unit in Kubernetes. Runs the application components **Flask** and **Nginx** together, sharing storage and network resources.	| **Necessity:** Provides a way to manage and scale application components. <br> **Alternatives:** Standalone Containers(independently run without orchestration), Docker Compose	|
| Docker	| Containerization platform that used for application and its dependencies, ensuring consistent environments across development and production.	| **Necessity:** Provides isolation, consistency, and portability. <br> **Alternatives:** Virtual machines, traditional server deployments.	|
| Containers	| Encapsulate the application code and dependencies and run applications (**Flask**, **Nginx**) consistently across different environments.	| **Necessity:** Ensure lightweight and portability of the application. <br> **Alternatives:** Virtual Machines, Serverless Functions	|
| Persistent Storage	| Provides nonvolatile storage for application data. Ensures that data persists even when the individual pods stop.	| **Necessity:** Essential for applications that require data storage, such as databases. <br> **Alternatives:** Cloud Storage Services(AWS S3 or GCP Cloud Storage for object storage)	|
| Flask	| Python web framework used to develop the CookBook API application. | **Necessity:** Provides routing, request handling, and application structure. <br> **Alternatives:** Node.js, Django, FastAPI |
| Gunicorn	| Application server for running Python web application.	| **Necessity:** Manages worker processes efficiently. <br> **Alternatives:** Tomcat	|
| Nginx	| Web server that handles HTTP and HTTPS requests and act as a reverse proxy in front of Gunicorn.	| **Necessity:** Efficiently handles HTTP requests, provides buffering. <br> **Alternatives:** Apache HTTP Server	|

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---


## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

:pencil2: Used "Grammarly" and "quillbot" for the correction of the grammar.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Client Implementation and diagrams |Amanda|9h| 
|Production Deployment and diagrams|Shehan|9h| 
|Wiki writing and code changes|Hans|6h| 
|Team meeting | All|4h| 
||||