# XSS Game: Level 3

Mission Objective: Inject a script to pop up a JavaScript alert() in the app.
* Now time to see how to get this to work for an app that hides its code more thoroughly.

This is what level three looks like:

<img width="707" height="360" alt="image" src="https://github.com/user-attachments/assets/2a98cf2b-ba44-49a4-8d9d-84f307bd2e37" />

## First Step

Test what we know, look for flaws in the URL and images displayed seeing if we can inject code into them.

Saddly none work, we will need to find a new apporach.

<img width="706" height="350" alt="image" src="https://github.com/user-attachments/assets/8804772e-248a-4d77-94cf-ca01b74a89cd" />

## Second Step

Since <Script> isn't going to work, we are going to need to something like last time, try and use the onerror element to inject code.

insert `<img src=x onerror="alert()">`

<img width="705" height="359" alt="image" src="https://github.com/user-attachments/assets/477bc6cf-7f7f-4e13-b797-e56d0fe2e2c7" />

It didn't work. Seems like its adding the code into the #1, lets close that and test it again.

After frame#1 add: `'><img src=x onerror="alert()">`   -- " frame#1'> " ends the frame element, and then injects the following code.

<img width="446" height="219" alt="image" src="https://github.com/user-attachments/assets/492d838d-e4b2-4e62-94d1-d545b3bfcf65" />

Finished Level 3. On to level 4.





