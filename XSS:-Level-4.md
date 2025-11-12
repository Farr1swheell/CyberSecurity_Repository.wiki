# XSS Game: Level 4

Mission Objective: Inject a script to pop up an alert() in the context of the application.

This is what level four looks like:

<img width="700" height="354" alt="image" src="https://github.com/user-attachments/assets/3aee7b68-d137-415c-aad2-e110a5b06ab0" />

Time to see if we can break in.

## First Step

Once again test what we know from the previous levels. Lets test a script int the URL.

Insert `?timer=<script>alert()</script>`

<img width="705" height="356" alt="image" src="https://github.com/user-attachments/assets/e2f12a1f-ad4b-4e38-8c42-bfcb3b9f54a6" />

Doesn't work, huh. lets try the onerror code.

Insert `<img src-x onerror="alert()">` and timer=<img src-x onerror="alert()">.

<img width="703" height="364" alt="image" src="https://github.com/user-attachments/assets/0a88eaa0-6d93-4897-8ad2-9d377d2756f6" />

Both didn't work, looks like we need to approach this differently.

## Second Step

Looking closer at the code, the code calls the Timer using parse tag attributes, meaning that they decode HTML values first. Let's try to add in a '.

looking in the error console, it says there is a missing ) after the quote.

<img width="1252" height="22" alt="image" src="https://github.com/user-attachments/assets/af80250e-b3c4-4ba6-b219-8b7604a48ab7" />

## Third Step

Let's insert our code! 

Insert into the text box: `');alert('`  -- Exits the parameter and injects the alert() code.

<img width="454" height="222" alt="image" src="https://github.com/user-attachments/assets/e36b4852-8093-47e5-8130-fddfac4aa28a" />

I have beaten this level. On to the next.


