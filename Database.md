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

The database for the Universal Price Tracker API allows users to register products and stores price information of each product from 3rd party web stores. The database follows a relational structure between users, products, and price history. It consists of three models: <strong>User</strong>, <strong>Product</strong>, and <strong>Price</strong>.

<strong>1. User</strong>

This model represents a user of the application. One user can create and track <strong>multiple</strong> products.


|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|positive integer|identification of the user|unique| primary key|
|email|string(128)|must be unique, not null|email address of the user|unique|-| 
|password|string(128)|not null|password|-|-|

---

<strong>2. Product</strong>

This represents a product the user wants to track. Each product belongs to <strong>one</strong> user and can have <strong>multiple</strong> associated prices.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|positive integer|identifier for the product|unique| primary key|
|user_id|int|must reference an existing user|identification of product owner|-|foreign key| 
|name|string(128)|not null|name of the product|-|-|
|url|string(512)|not null|source of the product|-|-|
|notes|string(512)|-|optional notes about the product|not required|-|
|active|boolean|true or false|indicates if the product is tracked|default=true|-|

---


<strong>3. Price</strong>

This model represents a product's price at a specific time, enabling tracking price changes historically.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|positive integer|identifier of the price entry|unique|primary key|
|product_id|int|must reference an existing product|identifies the product the price belongs to|-|foreign key| 
|value|float|must be a valid price, not null|recorded price of the product|-|-|
|timestamp|datetime|not null|time when the price was recorded|-|-|

---

The following diagram is a visual representation of the database that shows the relations between each model.

<img width="1345" height="362" alt="Screenshot 2026-02-09 175049" src="https://github.com/user-attachments/assets/1c028bee-09b8-4ebc-b373-355b3ca73348" />

Deletions work as follows: deleting a single price point has no effect on anything else. Deleting a product deletes all the price points associated with that product and deleting a user deletes all the products associated with the user along with all their price points.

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

# Use of AI

---

AI has not been used in this deliverable at all.

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Database Implementation | Miro Kakkonen | 2.0h | 
| Wiki Documentation | Nadira Tasnim | 1.5h | 
| Relations Diagram | Nadira Tasnim | 0.5h | 
| Review | Olli Puhakka | 0.5h |
| Flask project template | Olli Puhakka | 1.0h |
| README.md instructions | Olli Puhakka | 0.1h |
| Review | Jeremias Nevalainen| 0.5h |
| Initial Ideation | Everyone | 1.0h |
||||
