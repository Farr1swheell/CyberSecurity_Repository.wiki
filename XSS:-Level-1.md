
## XSS Game: Level 1

The first level demonstrates how scripts can be inserted into the URL of a website to acquire unauthorized access. 

This is what level one looks like:

<img width="600" height="740" alt="image" src="https://github.com/user-attachments/assets/102d051e-c1ca-49da-83f2-8db7963e4616" />

### First Step

Clicking into target code (toggle)

<img width="704" height="296" alt="image" src="https://github.com/user-attachments/assets/22f8fdd7-4192-4f9f-a081-620ee0188198" />

This demonstrates that the "query" is called as a variable meaning we can easily inject some code into the website. 

## Second Step

Test out the URL takes Query requests:

For instance adding to the end of the URL: `query=<h1>Hello</h1>`

This results in:

<img width="698" height="328" alt="image" src="https://github.com/user-attachments/assets/3d704224-c80c-4876-9f7b-2f5caf20e7e0" >


This shows that we can inject html code into the website, meaning a `<script>` would work as well.

## Third Step

Insert: `query=<script>alert()</script>`

<br> <img width="447" height="220" alt="image" src="https://github.com/user-attachments/assets/8dcd6715-6ab1-46f9-8ce1-5c255a3041cd" />

WE did it!
