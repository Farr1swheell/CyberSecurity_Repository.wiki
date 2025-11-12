# XSS Game: Level 2

Mission Objective: Inject a script to pop up an alert() in the context of the application.
* The goal of this level is to display how easily XSS bugs can be introduced to complex apps.

This is what level two looks like:

<img width="600" height="822" alt="image" src="https://github.com/user-attachments/assets/c0f0c27f-1511-40ac-9500-ef598dd96717" />

## First Step

Test the same thing as last time: `query=<h1>Hello</h1>`

<img width="701" height="357" alt="image" src="https://github.com/user-attachments/assets/abf4938c-3ac0-4a96-8a60-49094cd86301" />

Didn't work. Time to try something new.

## Second Step

Try typing the code directly into the messaging system.

Add `<h1>Hello</h1>` into the messaging app.

This results in the following:

<img width="496" height="133" alt="image" src="https://github.com/user-attachments/assets/dd610f82-7ede-4a7b-bc56-743c2a67cf0e" />

It works! 

## Step 3

Now that we know that code can be inserted into the messaging app, lets try implanting our own script.

insert: `<Script>alert()</Script>`

<img width="487" height="68" alt="image" src="https://github.com/user-attachments/assets/d6b83267-991c-4c46-bc01-50fbd35bbce0" />

Huh, that didn't work, this means that the code is reacting but not allowed to escape the messaging it was designed for, time to take a new approach.
## Step 4 

Since `<script>` didn't work, lets now try entering a onerror script now.

Type in: `<img src=x onerror="alert()">`  -- This causes the messaging system to try and open an invalid image, thus triggering the onerror code, causing the alert() to escape.

<img width="443" height="206" alt="image" src="https://github.com/user-attachments/assets/ec3dbb57-da74-4af1-a73c-f5659a8071db" />

Victory, On to the next level.