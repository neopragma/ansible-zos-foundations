[Back to Labs](../labs.md)

# Lab: Linux 1: Work with files and directories

## Goal 

Practice using the command line to work with files and directories.

## Steps

### Step 1. Connect to your Ansible Control Node via ssh

Sign on to the Ansible Control Node assigned to you for the class.  

### Step 2. Find the absolute path of your home directory 

Use the appropriate Linux command to display the full path of your home directory.

### Step 3. List the contents of your home directory

Use the appropriate Linux command to list the contents of your home directory, showing details of the entries. 

### Step 4. Create and load a text file

Use the ```touch``` command to create a file named ```animals.txt``` in your home directory. 

Use the ```echo``` command to write the following records into file ```animals.txt```:

```shell
Herman loves dogs.
Steven eats dogs.
Shelly loves cats.
Arthur hates dogs.
Elmira hates cats.
Roberta eats cats.
```

### Step 5. Display lines from the file that match various patterns

Use the ```grep``` command to display the line numbers and text for lines in ```animals.txt``` that match various patterns in order to display the following lines on the console using ```echo```. 

For each case, write a one-line ```echo``` command that outputs all the lines.

Case 1:

```shell
These people love animals:
1. Herman loves dogs.
3. Shelly loves cats.
```

Case 2:

```shell
These people have an opinion about dogs:
1. Herman loves dogs.
2. Steven eats dogs.
4. Arthur hates dogs.
``` 

Case 3:

```shell
Lock up your pets when these people come to visit:
2. Steven eats dogs.
6. Roberta eats cats.
```

#### Hints 

- You can embed a ```grep``` command inside the quoted text you pass to ```echo``` using the pattern $(command args).
- To have ```echo``` output a newline character, type backslash-n (\n).
- To make ```echo``` honor the newline character rather than treating it as plain text, specify the ```-e``` option on the ```echo``` command.

### Step 6: Copy and move files 

Create a directory under your home directory named ```temp1```. 

Copy the file ```animals.txt``` to directory ```temp1```. 

Create a second directory under your home directory named ```temp2```.

Change to directory ```temp2```.

Using a single ```mv``` command, move file ```animals.txt``` from directory ```temp1``` to directory ```temp2``` and rename it to ```people.txt```.

Change to your home directory.

Using a single ```rm``` command, delete directories ```temp1``` and ```temp2``` along with their contents. 

### Step 7: Find the installed version of ansible

Run the ```ansible``` program with the appropriate command-line argument to make it display its version.
