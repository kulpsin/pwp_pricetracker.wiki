# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastucture (either Docker or server)</li>
</ul>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<bloquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

Resource : Price
Methods:
GET /products/{product}/prices
POST /products/{product}/prices
GET /products/{product}/prices/{timestamp}
DELETE /products/{product}/prices/{timestamp}
where product is HRUID of the product and timestamp is ISO 8601 timestamp

Request headers:
	Authorization (POST, DELETE)
	Content-Type (POST)
Response headers:
	Content-Type
	Location (POST)

Media type:
	application/json
	Data is represented as JSON objects
	Timestamps use ISO 8601 format
	Price is a numeric value

Request example (POST):
```
{
"price": 4.9,
"timestamp": "2020-03-14T15:32:52"
}
```
Response examples (GET, POST):
GET /products/{product}/prices
Get full price history
```
[
{
"price": 0.72,
"timestamp": "2020-03-14T15:32:52"
},
{
"price": 4.9,
"timestamp": "2020-03-15T10:10:10"
}
]
```
GET /products/{product}/prices/{timestamp}
Get single price snapshot
```
{
"price": 4.9,
"timestamp": "2020-03-14T15:32:52"
}
```
POST /products/{product}/prices
Creates a new price snapshot
Status: 201 Created
Location: /products/teddy-bear-1/prices/2020-03-14T15:32:52 (No response body)
DELETE /products/{product}/prices/{timestamp}
Status: 204 (No response body)

Errors:
All responses (including errors) use Content-Type: application/json

400 Bad request:
```
{
  "error": "Bad Request",
  "message": "timestamp is required"
}
```
401 Unauthorized
```
{
  "error": "Unauthorized",
  "message": "Authentication required"
}
```
404 Not Found
```
{
  "error": "Not Found",
  "message": "Product or price not found"
}
```
409 Conflict
```
{
  "error": "Conflict",
  "message": "Price entry error"
}
```
415 Unsupported Media Type
```
{
  "error": "Unsupported Media Type",
  "message": "Request content type must be JSON"
}
```




Resource : User
Methods:
GET /users
POST /users
GET /users/{user}
PUT /users/{user}
DELETE /users/{user}
where user is UUID

Request headers:
	Authorization (GET all users, GET single, PUT, DELETE)
Content-Type (POST, PUT)
Response headers:
	Content-Type
	Location (POST)
	X-Api-Key (POST)

Media type:
	application/json
	Data is represented as JSON objects
	User identifiers are UUID strings

Request example (POST):
POST /users
Create a new user
```
{
  "email": "user@example.com",
  "name": "John Doe"
}
```
PUT /users/{user}
Update user details
```
{
  "email": "newemail@example.com",
  "name": "John Doe"
}
```
Response examples (GET, POST):
GET /users 
```
[
{
"uuid": "123e4567-e89b-12d3-a456-426614174000",
"email": "user@example.com",
"name": "John Doe"
},
{
"uuid": "123e4567-e98b-22d3-a456-42661422200",
"email": "user2@example.com",
"name": "John Moe"
}
]
```
GET /users/{user}
Get single user
```
{
  "uuid": "123e4567-e89b-12d3-a456-426614174000",
  "email": "user@example.com",
  "name": "John Doe"
}
```
POST /users
Creates a new user
Status: 201 Created
Location: /users/123e4567-e89b-12d3-a456-426614174000 
X-Api-Key: generated-api-key-value (No response body)
DELETE /users/{user} 
Status: 204 (No response body)
PUT /users/{user}
Status: 204 (No response body)

Errors:
All responses (including errors) use Content-Type: application/json

400 Bad request:
```
{
  "error": "Bad Request",
  "message” : "Invalid user data"
}
```

401 Unauthorized
```{
  "error": "Unauthorized",
  "message": "Authentication required"
}
```
403 Forbidden
```
{
  "error": "Forbidden",
  "message": "Admin privileges required"
}
```
404 Not Found
```
{
  "error": "Not Found",
  "message": "User not found"
}
```
409 Conflict
```
{
  "error": "Conflict",
  "message": "Email already exists"
}
```
415 Unsupported Media Type
```
{
  "error": "Unsupported Media Type",
  "message": "Request content type must be JSON"
}
```


Resource : Product
Methods:
GET /products
POST /products
GET /products/{product}
PUT /products/{product}
DELETE /products/{product}
where product is HRUID of the product

Request headers:
	Authorization (POST, PUT, DELETE) 
Content-Type (POST, PUT)
Response headers:
	Content-Type
	Location (POST)

Media type:
	application/json
	Data is represented as JSON objects
	Product identifiers are HRUID strings

Request example (POST):
POST /products
Create a new product
```
{
  "name": "Teddy Bear",
  "description": "Soft toy",
  "price": 19.99
}
```
PUT /products/{product}
Update existing product
```
{
  "name": "Teddy Bear",
  "description": "Soft toy",
  "price": 29.99
}
```
Response examples (GET, POST):
GET /products
```
[
{
"name": "Teddy Bear",
"description": "Soft toy",
"price": 19.99,
"hruid": "teddy-bear-1"
},
{
"name": "Teddy Bear Pro",
"description": "Premium toy",
"price": 39.99,
"hruid": "teddy-bear-2"
}
]
```
GET /products/{product}
Get single product
```
{
  "name": "Teddy Bear",
  "description": "Soft toy",
  "price": 19.99,
  "hruid": "teddy-bear-1"
}
```
POST /products
Creates a new product
Status: 201 Created
Location: /products/teddy-bear-1 (No response body)
DELETE /products/{product} 
Status: 204 (No response body)
PUT /products/{product}
Status: 204 (No response body)

Errors:
All responses (including errors) use Content-Type: application/json

400 Bad request:
```
{
  "error": "Bad Request",
  "message” : "Invalid product data"
}
```

401 Unauthorized
```
{
  "error": "Unauthorized",
  "message": "Authentication required"
}
```
404 Not Found
```
{
  "error": "Not Found",
  "message": "Product not found"
}
```
409 Conflict
```
{
  "error": "Conflict",
  "message": "Product already exists"
}
```
415 Unsupported Media Type
```
{
  "error": "Unsupported Media Type",
  "message": "Request content type must be JSON"
}
```



---

[Pricetracker API documentation](https://pwp.puhakka.dev/apidocs/)

---

# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**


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

<img width="1080" height="720" alt="image" src="https://github.com/user-attachments/assets/82b1d031-4218-4854-aaab-725ba170226e" />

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
- **Azure/Hetzner Cloud**: Ubuntu cloud instance and DNS. Alternatives : [AWS](https://aws.amazon.com/) and [GCP](https://cloud.google.com/)
- **nginx**: Reverse proxy. Handles TLS/SSL and proxies the traffic to the application container. Alternatives : [Apache HTTP Server](https://httpd.apache.org/) and [Traefik](https://doc.traefik.io/traefik/). Nginx was selected because it is widely used web server.
- **Let's Encrypt + certbot**: Certbot handles the creation and renewal of SSL/TLS certificate from Let's Encrypt. Alternatives : [acme.sh](https://github.com/acmesh-official/acme.sh) and [ZeroSSL](https://zerossl.com/)
- **Docker**: The application is running in a Docker container. Docker Compose is utilized for easier commands. Automatically restarts the container if it crashes or if the system is rebooted. Alternatives : [Podman](https://podman.io/) and [Virtual Machines](https://en.wikipedia.org/wiki/Virtual_machine)
- **Alpine**: The OS running in the container. Lighter than Ubuntu. Alternatives : [Debian](https://www.debian.org/) and [Ubuntu](https://ubuntu.com/)
- **gunicorn**: Python WSGI server: serves the Flask application. Alternatives : [uWSGI](https://uwsgi-docs.readthedocs.io/) and [Waitress](https://docs.pylonsproject.org/projects/waitress/). Gunicorn was selected because it is easy to use application server for Flask projects.
- **Flask**: The application framework. Alternatives : [Django](https://www.djangoproject.com/) and [FastAPI](https://fastapi.tiangolo.com/). Flask framework was selected because the course material was created using Flask.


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
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---

# Use of AI

---

**Miro**: Gemini was used for general debugging when console commands were failing.\
**Jeremias**: Gemini was used in debugging error messages when initializing Docker deployment.\
**Olli**: No AI was used at this time.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| OpenAPI docs | Olli Puhakka | 6.5h |
|OpenAPI| Jeremias Nevalainen | 6.0h | 
| Docker Init | Jeremias Nevalainen | 5.0h | 
| Cloud deployment | Miro Kakkonen | 6.0h |
| OpenAPI proofreading | Miro Kakkonen | 1.0h |
| Docker deployment testing | Olli Puhakka | 2.0h |
| Documentation| Jeremias Nevalainen | 3.0h |
| Readme changes | Olli Puhakka  | 0.5h |
|||| 
