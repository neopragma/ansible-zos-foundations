[Back to Labs](../labs.md)

# Lab: Linux 2: Write a simple shell script

## Goal 

Practice looking up information in documentation or online, constructing statements that incorporate references to environment variables and that embed commands, and setting a file to "executable."

## Steps

### Step 1. Connect to your Ansible Control Node via ssh

Sign on to the Ansible Control Node assigned to you for the class.  

### Step 2. Find the environment variable containing the current userid 

Use the appropriate Linux command to list the environment variable settings. Optionally, pipe the output from that command into ```grep``` to look for variable names that you think might contain the current userid. 

### Step 3. Find the environment variable containing the current shell

Use the appropriate Linux command to list the environment variable settings. Optionally, pipe the output from that command into ```grep``` to look for variable names that you think might contain the path to the current shell. 

### Step 4. Read about the date command and how to extract today's name

The Linux ```date``` command returns the current date and time as a string that includes various fields. Look for documentation or examples online that show how to extract just the name of the day, like "Wednesday" or "Saturday". 

### Step 5. Find out how to extract just the basename from a file path

Search for information about how to extract the basename (the last segment of the filename) and discard the rest of the path string. For example, given a path of ```/home/blaster/thingy/whatsit```, the basename is ```whatsit```.

### Step 6. Write a single echo command with embedded references to environment variables and commands 

Write an ```echo``` command that will display the following string when the current userid is "elizabeth," the current shell is "/bin/bash", the system name returned from ```uname``` is "Linux," and the current day is a Tuesday. 

Do not hard-code the values. Embed references to environment variables and Linux commands within the quoted string you pass to the ```echo``` command to pick up the values from the system: user name, shell name, system type, day.

```shell
elizabeth likes working with bash on Linux this fine Tuesday.
```

#### Extra credit

Make the first letter of the user name upper case:

```shell
Elizabeth likes working with bash on Linux this fine Tuesday.
```

Note: You can still do all this with a single ```echo``` command. Search online to discover how to uppercase the first letter of a word in bash.

### Step 7: Save the echo command in a file and make the file executable 

When you're satisfied with the ```echo``` command, save it to a file. 

Look up how to change a file's _mode_ to make it executable, and do so. 

The file is now a script. Execute it with

```shell
./myscript
``` 

(or whatever you named it).