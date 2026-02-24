# Part 1: GIT

## Install git on docker01

Since Git is pre-installed on Ubuntu 24.04.2 systems, we don't need to perform the actual installation steps. 

## Clone 

Clone your GitHub page to docker01. In my case, I cloned my GitHub repo, as shown in the example below. 

<img width="1408" height="400" alt="image" src="https://github.com/user-attachments/assets/d78d3cf1-b984-4717-944d-8d5aad53bd9c" />

## Create a Directory Structure

Next, we will need to create a directory structure within the local repo. This will help us organize anything saved on our local machine and upload it to GitHub. 

<img width="1016" height="230" alt="image" src="https://github.com/user-attachments/assets/c0b0f6d8-2d57-4fd8-94ec-d2a80e24942b" />

## Add, Commit, Push

<img width="915" height="260" alt="image" src="https://github.com/user-attachments/assets/7fd5100b-c916-4de4-a3bb-54bbc006b8da" />

### Authentication Error

More than likely, there will be an authentication error when performing this for the first time with a repo. 

<img width="1542" height="166" alt="image" src="https://github.com/user-attachments/assets/0c2a30d5-fd55-438f-b3f7-db361041aa39" />

We will need to create a Personal Access Token to continue with our push command. 

* Go to GitHub → Settings → Developer Settings
* Select Personal Access Tokens → Tokens (classic)
* Fill in the required scopes (all except delete repositories)
* Save the token — you'll only see it once

To update remote credentials to GitHub run the following commands:

`git remote -v  # Checks and displays the current URL first`

`git remote set-url origin https://USERNAME:TOKEN@github.com/GITUSERNAME/REPOSITORY`

Now you should be able to run the push command with no issues. 

***

# Deliverable 1: shows the configuration files (not your wiki) added to your github site.

<img width="1896" height="297" alt="image" src="https://github.com/user-attachments/assets/dd47c54e-0c66-4103-b673-d7cdc3201d13" />

***

## Recovery: 

You can always recover files deleted locally by doing a Git checkout. Delete the README.md file from the local repo on docker01, then restore it. 

***

# Deliverable 2:

<img width="1148" height="252" alt="image" src="https://github.com/user-attachments/assets/1a0662f4-3775-426a-8d5e-9cbe3cd76608" />

***

## Git on Windows: 

Now we can install the 64-bit version of Git on mgmt01 using all of the default install components. 

## Clone on mgmt01

Now we must clone the repo on the new bash line of git that was just installed on mgmt01.

<img width="1034" height="298" alt="image" src="https://github.com/user-attachments/assets/8d4cccc1-b649-4211-a786-3b081d5276de" />

## Modify repo

Create a mgmt01 directory with a README.md file with some arbitrary content.

<img width="1124" height="678" alt="image" src="https://github.com/user-attachments/assets/a446509e-3c5a-45e2-a4ea-974eacc4cd19" />

Add, commit, and push to GitHub.  You may notice that Git is caching your credentials on Windows. It also grabs your username and email address.

***

# Deliverable 3:

<img width="2508" height="558" alt="image" src="https://github.com/user-attachments/assets/adeec935-ba89-49a6-9942-53220db8baf0" />

***

# Edit file

Oops... the intent was to include the actual hostname in the README file.  Figure out the correct use of echo to make that happen.  

# Deliverable 4.  Re-commit with the comment, “oops”, and push.

<img width="1058" height="788" alt="image" src="https://github.com/user-attachments/assets/9e3563e2-cec7-4b61-98f1-3314079847da" />

***

## Git pull

Now, the local repository on docker01 is out of sync with the online version because the push from mgmt01 hasn't been reflected in it. Let's sort that out.

<img width="1124" height="680" alt="image" src="https://github.com/user-attachments/assets/be56609a-1ad1-44d0-8ffe-a56bf61deb87" />

***

# Part 2: Hardening SSH

Clone your tech journal to web01.  You will need to install Git.

Once GIT is installed, you can clone the repo the same way as before. 

`sudo git clone https://USERNAME:TOKEN@github.com/USERNAME/REPOSITORY`

Let's organize our local repository a bit and then push the changes up to GitHub.  We are going to create a few directories and a shell script called secure-ssh.sh

