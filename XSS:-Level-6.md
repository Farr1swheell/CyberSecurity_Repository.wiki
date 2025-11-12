# XSS Game: Level 6

Mission Objective: Find a way to make the application request an external file which will cause it to execute an alert().


This is what level six looks like:

This one is a doozy. 

## First Step

First lets test if anything we learned can be helpful here, however it seems like we will need to have this code call for a file with our payload.

<img width="704" height="360" alt="image" src="https://github.com/user-attachments/assets/016b6ffa-1329-405a-a4c0-712f2746056a" />

No suprise there.

## Second Step

Lets see what can be loaded.. 

lets try `https://xss-game.appspot.com/level6/frame#google.com` or `https://xss-game.appspot.com/level6/frame#yahoo.com`

<img width="703" height="238" alt="image" src="https://github.com/user-attachments/assets/8f57bb93-9de0-414c-9594-8071886ef3ca" />

<img width="703" height="238" alt="image" src="https://github.com/user-attachments/assets/be755401-6347-4059-89e7-e164332bfdce" />

Both work, we're getting there.

## Third Step

Lets create a payload: 
* data: -- Allows one to embed data directly into URL
* text/plain -- tell browswer to treat content as plain text.
* ,alert() -- Javascript code wanted to inject into the code.

Insert: `data:text/plain,alert()`

<img width="446" height="220" alt="image" src="https://github.com/user-attachments/assets/72d37e1e-ec71-454c-8b37-d90b1efa083d" />

VICTORY WE DID IT! AND I GOT CAKE!

<img width="940" height="528" alt="image" src="https://github.com/user-attachments/assets/963cff20-848d-4141-9640-2dd44c1ebb59" />


