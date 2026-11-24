[Back to Labs](../labs.md)

# Lab: Getting Started 5: Verify access to USS via omvs or iShell

## Goal 

Ensure you are able to access a USS command line on the lab z/OS instance.

## Steps

### Step 1. Connect to z/OS and sign on to TSO

If you logged off TSO after the last lab, sign on again. 

### Step 2. Navigate to the TSO Command panel in ISPF (usually Option 6)

Enter the command ```omvs```. If your z/OS userid is defined correctly, this should take you to a USS command line. To return to ISPF, type ```exit``` at the command line and press Enter.

Some people who have previous experience working with MVS are more comfortable using the iShell interface to USS. If you prefer iShell, type ```ishell``` on the TSO Command line and press Enter. 