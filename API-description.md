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

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

The Universal Price Tracker API offers functionalities for users to track price changes of products on 3rd party web stores. A registrated user can add an URL to be tracked and a separate worker will fetch these URLs periodically and enable price history information to be available via API. Price history information is publicly available, but adding new URLs and email alerts requires a registration. The API supports grouping multiple URLs to a Product resource, which allows the system to evaluate multiple price sources for the product.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The API permits users to start product price tracking. The price tracker contains lists of users, trackable products and customizable alerts. A user has a profile, basic information and at minimum an email address. A product is user specific, and contains a list of sources to be tracked, and expiration date. Users can create a new product, modify existing products owned by them, and make a copy of an existing product not owned by them. An alert is product-specific and contains a product price threshold for the alert to be sent. Users can set an alert with a specific price threshold and disable existing alerts. A source contains the external URL of the trackable source and a list of timestamped price events. Users can add/remove sources to/from their products. Timestamped price events are aggregated to price history information and users can view this information.

![Concept diagram](images/Concept_diagram.drawio.svg)

---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

A client application can provide an easy way to add, view, modify and delete tracked products and alerts for the user. These operations are implemented in the Web API so the client implementation is straightforward. The application can also provide convenient price history tables and diagrams for tracked products. The Web API provides both product-level and source-level price history endpoints which can be utilized.

It is also possible to create a service which utilizes only the public routes which do not require a user account. This service could fetch lists of tracked products, their price history and generate interesting statistical views based on those.

The Web API also provides a set of restricted routes for posting the latest price information which are not available for default users. These routes are used by approved workers, which will periodically scrape the products with active tracking set.

---

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

### Price2Spy

[Price2Spy](https://www.price2spy.com/api/documentation/api-reference-guide.html) REST API ([swagger documentation](https://api.price2spy.com/rest/swagger-ui.html)) resembles the functionality of the Universal Price Tracker. Users can create suppliers, brands, products and urls and configure the price check interval, target price, priority and more. The API can be used to get all the resources and pricing data related to them. The service is aimed for monitoring e-commerce competitors and setting alerts and dynamic pricing based on market changes.

The API utilizes CRUD methodology by prefixing endpoints with words "delete", "get", "insert" and "update" (exception: automatch-url endpoints). The used HTTP methods are not consistent with this: some read operations are implemented using POST request with body containing the parameters, instead of utilizing path or query parameters with a GET request. For example, `POST /get-urls` requires JSON body with `id`, `idMode` and `searchMode` parameters. Also `/update-product` and `/update-url` endpoints use POST request instead of PUT/PATCH.

The [API Reference Guide](https://www.price2spy.com/api/documentation/api-reference-guide.html) presents a usage scenario where external client uses `POST /insert-product` and `POST /insert-url` endpoints to trigger the monitoring of the price changes. The client can then use `POST /get-current-pricing-data` endpoint to fetch up-to-date pricing information. It is recommended to store the relevant values from the responses on the client-side and run the `POST /get-current-pricing-data` periodically in order to limit the traffic between application and the Web API. The API has a hard 4 request per second rate limit. The Product's have targetPrice and costPrice attributes, but it is unclear if the user can configure some automation trigger with these or if they need to implement it on the client-side.

### Finnish non-API alternatives

If all the user needs is a notification via email when a product's price drops below a threshold, [hinta.fi](https://hinta.fi) offers "Hintahälytys" feature and [hintaopas.fi](https://hintaopas.fi/) offers "Hintavahti".

---

# Use of AI

---

AI has not been used for this deliverable at all.

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Overview | Olli Puhakka | 0.6 h |
| Main concepts | Olli Puhakka | 1.5 h |
| API Consumers | Olli Puhakka | 0.5 h |
| Related Work: Price2Spy + non-API | Olli Puhakka | 1.7 h |
| Editing | Miro Kakkonen | 0.5h |
| Review | Jeremias Nevalainen | 0.3h |
|Review| Nadira Tasnim| 0.3h |

