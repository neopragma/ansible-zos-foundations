[Back to Labs](../labs.md)

# Lab: JSON 1: Process JSON in Ansible

## Goal 

Write an Ansible playbook that can extract elements from a JSON document.

## Steps

### Step 1. Complete the starter code for the playbook

Modify ```/ansible/playbooks/process_json.yml``` to define a var in YAML corresponding to the following JSON:

```shell 
{
  "document": {
    "jobname": "PIGLIST",
    "rc": 4,
    "desc": "List fictional pigs",
    "swine": [
      { "name": "Porky Pig", "origin": "Looney Tunes" },
      { "name": "Napoleon", "origin": "Animal Farm" },
      { "name": "Miss Piggy", "origin": "The Muppets" }
    ]
  }
}
```

### Step 2. Complete the part of the playbook that displays the results 

Complete the missing code in ```/ansible/playbooks/process_json.yml``` to display the following elements from the JSON document:

- jobname
- desc
- third array element (Miss Piggy's name and origin)

### Step 3. Follow the Git-GitHub-Control Node workflow

Commit your changes locally, then push to GitHub, then pull on your Control Node. 

### Step 4. Run the playbook from the command line

Run the ```ansible-playbook``` command on your Control Node to execute the playbook.
