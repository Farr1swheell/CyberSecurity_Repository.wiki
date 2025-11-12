# XSS Game: Level 5

Mission Objective: Inject a script to pop up an alert() in the context of the application.

This is what level five looks like:

<img width="706" height="364" alt="image" src="https://github.com/user-attachments/assets/22331053-149e-45d7-b2dd-c632713a40d2" />

Time to hack into bootleg Google.

## First Step

Let's look through the code and see if we can spot where we may be able to exploit. 

Looking through the code, I have noticed that the way this code calls `Next` Can be exploited.

<img width="316" height="31" alt="image" src="https://github.com/user-attachments/assets/3c01ac13-e8af-4adf-8482-de158d35e111" />


Adding Next to this template: `<a href='javascript:doSomething()'>...</a>`   -- This allows for us to input our own code the same way.

## Second Step 

Time to exploit the `next` call. 

Insert the identifier javascript: `javascript:alert()` -- Into the "Enter Email" section.

<img width="444" height="222" alt="image" src="https://github.com/user-attachments/assets/a80c6a8c-8ed5-473f-8754-2d9f0768a65a" />

Level 5 was pretty quick, lets finish off strong.
