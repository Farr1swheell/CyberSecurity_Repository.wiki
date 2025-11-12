## Question
The password for the next level is stored in a file called readme located in the home directory. Use this password to log into bandit1 using SSH. Whenever you find a password for a level, use SSH (on port 2220) to log into that level and continue the game.

***

### Step 1

Log into bandit 1 with `ssh -p 2220 bandit0@bandit.labs.overthewire.org` and use the password of bandit0 to log in.


### Step 2
First lets test what files are within the bandit0 directory with `ls`.
`ls` 

Seeing that readme is the only file, lets try and open it.
<br> `cat readme`

<img width="835" height="229" alt="image" src="https://github.com/user-attachments/assets/524c148a-288a-4851-a0c1-3aa5a62b5796" />

Password is: ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If