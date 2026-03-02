# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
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

|  Resource name      | Resource url                             | Resource description       | Supported Methods    | Implemented |
|:-------------------:|:----------------------------------------:|:--------------------------:|:--------------------:|:-----------:|
| UserCollection      | /api/users/                              | List of all users          | GET, POST            | Yes         |
| UserItem            | /api/users/{user}                        | Individual user            | GET, PUT, DELETE     | Yes         |
| ProductCollection   | /api/products/                           | List of all products       | GET, POST            | Yes         |
| ProductItem         | /api/products/{product}/                 | Individual product         | GET, PUT, DELETE     | Yes         |
| PriceCollection     | /api/products/{product}/prices/          | Price history of product   | GET, POST            | Yes         |
| PriceItem           | /api/products/{product}/prices/{price}   | Individual price datapoint | GET, DELETE          | Yes         |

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
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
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

Testing has helped especially the authentication and the authorization development. And running tests every now and then helps to spot bugs sooner than later (regression testing).

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

**Addressability**: Every resource in the API has a unique URI that identifies it.

**Uniform interface**: The API uses standard HTTP methods consistently across resources: GET for retrieving data (e.g. `GET /api/products/`), POST for creating new resources (e.g. `POST /api/products`), PUT for updating existing resources (e.g. `PUT /api/products/{product}/`) and DELETE for deleting them (e.g. `DELETE /api/products/{product}`). Responses also use standard status codes.

**Statelessness**: Aside from authentication, the server maintains no client information between requests and each request is independent.

**Connectedness**: The API includes links in responses to guide clients to related resources. For example, when a new product is added with a POST request, the returned header includes the location of the newly created resource (e.g. `/api/product/new-product-1`).

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

URL converters are utilized for all the URL parameters:

- `{product}`: `hruid` <-> `Product` object
- `{price}`: `timestamp` <-> `Price` object
- `{user}`: `uuid` <-> `User` object

This is the simplest way to convert URL parameters to their corresponding database objects. The trade-off is that it adds an extra layer of abstraction, which can make debugging more difficult if something goes wrong with the conversion. However, it also makes the code cleaner and more maintainable, as it centralizes the conversion logic in one place (the converter classes) rather than scattering it throughout the codebase.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

Schema validation is used for all resources. All fields are checked to be of appropriate type and format and required fields are marked as such.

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

Caching was implemented for all Product and Price related GET endpoints. Cache duration is 60 seconds everything
else but GET .../price/{timestamp}/ which has 3600. The 3600 was chosen because Price resource should be pretty
much immutable, so it is not important to check changes for that. 60 seconds feels like ok default for other
endpoints.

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

|  Resource name      | Resource url                             | Authentication shcema               | Implemented |
|:-------------------:|:----------------------------------------:|:-----------------------------------:|:-----------:|
| UserCollection      | /api/users/                              | GET=admin, POST=no,                 | Yes         |
| UserItem            | /api/users/{user}                        | GET=owner, PUT=owner, DELETE=owner  | Yes         |
| ProductCollection   | /api/products/                           | GET=no, POST=auth                   | Yes         |
| ProductItem         | /api/products/{product}/                 | GET=no, PUT=owner, DELETE=owner     | Yes         |
| PriceCollection     | /api/products/{product}/prices/          | GET=no, POST=worker                 | Partially   |
| PriceItem           | /api/products/{product}/prices/{price}   | GET=no, DELETE=worker               | Partially   |

Anyone can create user, only admins can get user listing. User can modify or delete themselves. Product and price
information is public, no auth on GET. Product posting requires authentication and modifying or deleting product
requires user to be the owner. Posting prices will require worker-status, but currently it is enough that the user
is authenticated, adding worker requirement when we are experimenting with workers.

An Apikey is automatically generated and distributed on user creation via 'X-Api-Key' header, which user must store.
There is no way for user to generate another key currently. Admin: when CLI tool add-admin-user is used, it prints the
admin-api key. Worker: add-worker-key CLI tool can be used to generate Apikey with worker=True status.

All Apikeys are generated serverside and only hash is stored. Currently hashlib.pbkdf2_hmac function is used to generate
the hash using sha256 algorithm with around 100.000 iterations. Hashing is being done automatically via setter function,
so there should not be possibility to store bare key by accident.

---

# Use of AI

---

The code was written in VS Code and GitHub Copilot was used for debugging as well as the occasional line autocomplete.

Olli: I have used locally installed Qwen3.5-35B-A3B-UD-Q5_K_XL model running on Llama.cpp to help with error debugging
tasks. It's a bit hit and miss, I think I need to play with model parameters more to get more useful output.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| App layout | Olli Puhakka | 1.5h |
| Authentication | Olli Puhakka | 2.0h |
| Authorization | Olli Puhakka | 2.0h |
| Tests: DB | Olli Puhakka | 2.0h|
| Tests: Cli | Olli Puhakka | 2.0h|
| Tests: Resources | Olli Puhakka | 12.0h |
| Pylint fixes | Olli Puhakka | 2.7h |
| Product resource implementation | Jeremias Nevalainen | 2.5h |
| Human-readable unique ID for products | Jeremias Nevalainen | 1.0h |
| URL converter (Product, User, Price) | Olli Puhakka | 2.2h |
| Location headers | Olli Puhakka | 1.0h |
| Code review | Olli Puhakka | 2.5h |
| User resource implementation | Nadira Tasnim | 1.5h |
| Price resource implementation | Miro Kakkonen | 2.5h |
| Code review & debugging | Miro Kakkonen | 3.5h |
| Manual API testing | Miro Kakkonen | 1.5h |
| Documentation | Miro Kakkonen | 2.5h |
| Documentation | Olli Puhakka | 0.5h |
| Bugfixing | Olli Puhakka | 4h |
||||

