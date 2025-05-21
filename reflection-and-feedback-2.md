# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---



:pencil2: Amanda Randombage

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---



:pencil2:

🖥️ Graphical User Interface (GUI)

Currently, the application only supports a Terminal User Interface (TUI). To enhance accessibility and user experience, the next step should be developing a web-based client using modern frontend frameworks such as React or Angular. This will make the application more user-friendly and enable a more interactive interface.

🔐 Authentication and Authorization

The current authorization method relies on a single API key, which presents several limitations: it lacks user-specific access control, roles or privileges, and expiration or rate-limiting mechanisms. To address these issues, the app should adopt a more robust authentication system using JWT-based authentication, OAuth 2.0, or session-based cookies. Additionally, implementing role-based authorization will allow the definition of user groups such as admin, editor, and viewer, enabling fine-grained access control and better security.

⚡ Performance and Scalability

The cuurent implementation of the application is equipped to handle big loads or limit per user requests. Introducing pagination and filtering for large datasets will reduce server load and improve response times. Rate limiting and asynchronous task processing will maintain responsiveness under heavy use. Even though we have already implemented caching, improving upon it using Redis or in-memory caches and optimizing database indexing will further boost efficiency. Preparing the infrastructure for horizontal scaling and integrating monitoring tools will ensure long-term reliability and maintainability.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

<b>Importance of Documentation</b>

I realized how crucial clear and up-to-date documentation is—for both the API and the client application. It helps onboard new developers, supports ongoing development, and prevents confusion during project handovers or pauses. I’ve learned to treat documentation as a continuous part of the process rather than an afterthought.

<b>Understanding Hypermedia</b>

Although I had prior experience with REST APIs, working with hypermedia was a new and experience. I now see how hypermedia enhances API consistency and flow.

<b>First-Time Experience with TUI</b>

While I’ve previously developed web-based clients, this was my first time building a Terminal User Interface (TUI) using the Python Curses library. It was a unique challenge that helped me better appreciate command-line application design and user interaction in non-GUI environments.

<b>Development Best Practices</b>

I also learned the value of writing test cases, maintaining consistent schema validation, and implementing error handling early in the development cycle. These practices help avoid last-minute debugging and improve code quality. Completing preliminary exercises before the main project would have provided a stronger foundation and clearer direction.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

Throughout the project, I encountered a variety of technical and practical challenges that significantly contributed to my growth as a developer:

<b>Writing Tests</b>

Achieving over 95% test coverage was one of the toughest aspects. Even after writing tests for all resources, including recipes, users, and reviews, we struggled to meet the target. The most difficult part was writing test cases for test data generation, which required a detailed understanding of internal logic and dependencies. Overall, writing effective tests demanded a solid grasp of the application’s architecture and component interactions.

<b>Implementing Hypermedia</b>

Integrating hypermedia into the RESTful API introduced complexity. Although it significantly improved API usability by offering navigable links to related resources, its implementation required iterative changes and a shift in design thinking. It was a valuable learning experience in designing user-friendly and consistent APIs.

<b>Maintaining Code Quality (Linting)</b>

Keeping a high lint score and adhering to strict code style guidelines proved to be challenging. Refactoring code to eliminate style violations without affecting functionality required attention to detail and consistency throughout the project.

<b>First-Time Experience with TUI</b>

Although I had prior experience with web-based clients, this was my first time developing a Terminal User Interface (TUI) using Python’s Curses library. It was a unique and rewarding challenge that taught me a lot about user interaction in CLI environments.

Despite facing multiple hurdles, the project was a valuable collaborative experience. Working with a team on a real-world application helped strengthen both technical and communication skills.



---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

I really enjoyed this course. It takes a hands-on learning approach that gives us a practical understanding of theoretical ideas. I think the different project milestones and excersises were structured and paced nicely.
As an imporvement I would like to suggest:

<ul>
	<li>Introducing Continuous Integration/Continuous deployment using tools like GitHub Actions, GitLab CI, or Jenkins.</li>
	<li>Automatically run tests, linting, and build/deployment processes on each push or merge to reduce manual errors and speed up delivery.</li>
	<li>Add automated test suites for unit, integration, and end-to-end testing using tools like Pytest, Postman/Newman, or Selenium for client-side.</li>
</ul>

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

## Resources allocation
|**Task** |**Estimated time**|
|:------: |:----------------:|
|Completing the analysis and reflection| 1h |
