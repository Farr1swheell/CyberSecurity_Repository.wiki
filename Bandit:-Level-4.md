## Question
The password for the next level is stored in the only human-readable file in the inhere directory. Tip: if your terminal is messed up, try the “reset” command.

***

### Step 1

You know what to do. `ls`.

<img width="220" height="42" alt="image" src="https://github.com/user-attachments/assets/8bd0de2a-a4d6-4122-b8da-083636988f6c" />

### Step 2
Once again there is an inhere directory. Let's see what's inside with the find command.

<img width="274" height="228" alt="image" src="https://github.com/user-attachments/assets/cb2b87f8-cb8d-4013-a4ab-a83b967749b2" />

### Step 3

Now we know some factors about this file. Specifically that it is the only readable file amongst them, thus lets use the `file` command to determine this.

Type: `file inhere/*`

<img width="337" height="207" alt="image" src="https://github.com/user-attachments/assets/92e3b789-e1a5-475d-b6cf-14864b4e8e43" />


### Step 4

Seems like File08 is the only readable file and the one we are looking for, lets open up the prize.

Type: cat `inhere/-file07`

<img width="335" height="39" alt="image" src="https://github.com/user-attachments/assets/7051dd57-f061-4fec-91bf-b58fa960cd79" />

Password is: 4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw
