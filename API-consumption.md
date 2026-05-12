# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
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

The client application can be used to add products, custom price data and queue LLM/VLM powered price check. The products are mapped to the owner of the api key used. The application displays the price data as table and as graph.js diagram. The added products are visible for all users.

The main goal for the client is to allow streamlined way to use the API's main functionality: price tracking.

---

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

![Use Case diagram](images/use_case_diagram.drawio.svg)

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

Client layout was not designed beforehand. Basic idea was that there will be two lists of products: own products and all products, and the user can go to product specific view where they could see price history data, like a graph.

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---

![Screen workflow diagram](images/screen_workflow.drawio.svg)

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
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

### User creation page

![GUI layout - Auth](images/gui_auth.png)

### Guest layout - All products

![GUI layout - Guest](images/gui_guest.png)

### My products

![GUI layout - My Products](images/gui_my_products.png)

### A product page

![GUI layout - Product](images/gui_product.png)


---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

The auxiliary service is a way for automatically retrieving the latest prices of products based on their URLs with the help of AI models. You can choose to use either OpenRouter for cloud-based requests or Ollama for local models, as well as either vision-language models (VLMs) or language models (LM).

If using a VLM, a screenshot of the web page containing the product is first retrieved with the help of Playwright. This image is then sent to a VLM whose job it is to output the price if one is visible in the image. If using an LM, this information is instead extracted from filtered HTML content extracted from the same source. If successful, the new price is appended to the list of prices related to that product with the current timestamp.

The service operates by continuously polling the REST API for pending price update jobs. It uses a dedicated worker API key to authenticate and claim the oldest available task. Once the AI model finishes processing the webpage and extracts the price, the worker sends a request back to the API to mark the job as completed and record the new price value (or log an error message if the extraction failed). This architecture ensures that the heavy AI inference happens completely in the background without blocking the main API server or client interface.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---


# Use of AI

---

Miro: Gemini 3.1 Pro was used for generating certain functions in the auxiliary service related to extracting screenshots and HTML from a provided URL. GitHub Copilot was used for coding autocompletions as well as generating code documentation.

**Olli**: [OpenCode CLI](https://opencode.ai/docs/cli/) + [Qwen3.6-35B-A3B-Q6\_K\_XL](https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF) was used for writing client code.
The OpenCode is basically an open source coding agent harness and I used the terminal user interface ([TUI](https://opencode.ai/docs/tui/)) directly.
The OpenCode was sandboxed with a simple [devcontainer](https://github.com/devcontainers/cli)-setup in order to control network and filesystem access.
The basic workflow for each iteration was following:
1. I'll describe what I want to accomplish next and ask the agent to generate a concise plan for that.
2. I'll inspect the plan and instruct the agent to modify it until I'm happy with the plan.
3. allow the agent to make changes to the codebase and run shell commands in the sandboxed environment.
4. I'll inspect the code generated, run tests (if any exists), build docker image and start the container for smoke testing the changes.
    1. If any issues arise on smoke testing, write an issue report including tracebacks and other error messages and give it to the agent. Often the issue is so minor that it's easier to fix it myself.
5. If the changes seem to be working fine, I ask the agent to generate a suitable commit message. I always push the changes to the github myself.

For the client implementation I executed approximately 20 iterations total if I remember correctly.


---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Main implementation of auxiliary service|Miro Kakkonen|13h| 
|Client testing|Miro Kakkonen|1h| 
| Client implementation | Olli Puhakka | 20h |
| Moving auxiliary service to separate container | Olli Puhakka | 4h |
| Documentation | Olli Puhakka | 2h |
| Auxiliary call from client | Jeremias Nevalainen| 5h |
| Client testing | Jeremias Nevalainen | 1.5h|
| Aux testing| Jeremias Nevalainen | 1h |
