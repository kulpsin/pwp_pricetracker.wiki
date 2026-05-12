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

Olli Puhakka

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

Immediate improvements that comes to mind:

- Move LLM task queue from REST API to RabbitMQ or similar. More correct tool for the job.
- Implement automation for price checking, so that prices will be checked daily/weekly. Remove ability to enqueue price checks for regular users. Perhaps a cron script which goes through active products and adds to queue the products with over 24h since last price update. Clicking enqueue manually gets old really fast, but it's been good for development phase.
- Implement automatic product deactivation when the product source page can't be found anymore (404). Also perhaps update the url if Permanent redirect takes to the product's new page.
- Add ProductUrl model: prevent Url duplication across users since they can reference the same object.
- Allow a product to have multiple ProductUrls: would enable comparison between different stores with the same product.
- Add limit on how often a product price can be checked (i.e. max once per hour).
- Client: allow clearing of credentials ("logout").
- Client: Remove ability to set prices for regular users.
- Client: mobile friendly layout.
- Client: disable/gray out the buttons which the user is not authorized to use, i.e. not owned products' Delete and Enqueue buttons.
- DB: Add support for PostgreSQL.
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

I improved my skills on writing test automations and api documentation, which was my goal for this project.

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

Main difficulties were on project management and workload sharing. Most effort on
the project work was done only near the deadline, which meant that I was able to
get feedback on my designs and code changes mostly near the deadline only. I
suppose we should have booked more internal meetings for planning and designing the
system instead of just coordinating via Discord text chat.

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

Some exercises took quite a bit time to do, but total time spent was ok I think. I don't have any comments, keep up the good work.

I know that it's larger matter than this course, but please evaluate the AI assisted coding rules. Open source agentic coding
frameworks like OpenCode are quite capable already, even with relatively small models. The agentic coding workflow is kind of
constant plan and code reviewing which is important skill on it's own. My perspective on this might be largely biased since
we're utilizing agentic coding tools at our work quite bit lately both for vibe-coding quick proof-of-concepts and more
securely. There are a lot of pitfalls on agentic coding and it would be useful to learn how to avoid those.

---

# Use of AI

**AI was not used for this section at all in any form.**
