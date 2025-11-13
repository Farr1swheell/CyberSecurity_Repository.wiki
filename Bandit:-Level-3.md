## Question
The password for the next level is stored in a hidden file in the inhere directory.

***

### Step 1

As always lets open up `ls` to try and see the files in this directory.

<img width="201" height="44" alt="image" src="https://github.com/user-attachments/assets/ab8861f8-8591-4ae3-a1f6-55ee823e01e9" />

### Step 2

Now, this time we can't just use cat to open the `inhere` directory. As shown:
 
<img width="269" height="60" alt="image" src="https://github.com/user-attachments/assets/33791965-e078-4a7c-b861-33e68059add2" />

instead we are going to use the `find` command. This command is used to search for files and directories within a specified directory hierarchy.

Type: `find inhere`

<img width="277" height="58" alt="image" src="https://github.com/user-attachments/assets/29c00097-5ce7-4cdb-978d-95180debf877" />

### Step 3

We can see the hidden file aptly named "Hiding-From-You". Now lets use our favorite command, `cat`.

Type: `cat inhere/...Hiding-From-You`

<img width="432" height="36" alt="image" src="https://github.com/user-attachments/assets/3168a344-e3fd-4042-9580-40b139de50f4" />

Password is: 2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ
