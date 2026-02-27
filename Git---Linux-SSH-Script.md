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

# Deliverable 5.  Provide a screenshot similar to the one below, that shows README.md being pulled.

<img width="1124" height="680" alt="image" src="https://github.com/user-attachments/assets/be56609a-1ad1-44d0-8ffe-a56bf61deb87" />

***

# Part 2: Hardening SSH

Clone your tech journal to web01.  You will need to install Git.

Once GIT is installed, you can clone the repo the same way as before. 

`sudo git clone https://USERNAME:TOKEN@github.com/USERNAME/REPOSITORY`

Let's organize our local repository a bit, then push the changes to GitHub.  We are going to create a few directories and a shell script called secure-ssh.sh

### Troubleshooting 

I came across an issue that relates to the following errors shown below. 

<img width="1512" height="450" alt="image" src="https://github.com/user-attachments/assets/5f2a629d-3350-4feb-ac9b-652f503cc589" />

To fix this permission issue, I had to add the web01 user to the group that can edit and add to the cloned GIT directory. Now we can continue with creating the directories. 

<img width="1280" height="138" alt="image" src="https://github.com/user-attachments/assets/c6d7d146-a2d7-4e7b-8976-c93495f3e172" />

<img width="1182" height="394" alt="image" src="https://github.com/user-attachments/assets/495536b5-7bd1-41a5-b6ca-5908363554b4" />

<img width="1893" height="433" alt="image" src="https://github.com/user-attachments/assets/c76aca51-5a1d-4667-82a3-17c329b386e6" />

# Deliverable 6:
Provide a screenshot that shows your submitted secure-ssh.sh file

<img width="701" height="310" alt="image" src="https://github.com/user-attachments/assets/296d32c8-41cc-429c-85ef-cc98a8fe4237" />

***

# RSA keypair

Create an RSA Keypair on web01, with no passphrase required.  Copy the PUBLIC key to the local repo, see the last two lines.

<img width="1200" height="802" alt="image" src="https://github.com/user-attachments/assets/29770d86-2334-4f21-8fa2-b278f90bd876" />

Now add, commit and push your web01 modifications.

# Deliverable 7:
Provide a screenshot that shows your public key on github.

<img width="1894" height="226" alt="image" src="https://github.com/user-attachments/assets/8ece6933-e4fe-45c2-8ab8-82a57fde2015" />

***

# Hardening Script

On docker01, pull to synchronize your repo.

<img width="1194" height="650" alt="image" src="https://github.com/user-attachments/assets/77fc86e0-8b37-4943-97f5-e93b3970b45c" />

<img width="1908" height="488" alt="image" src="https://github.com/user-attachments/assets/491686c0-2200-4e0b-b352-5ed2b1b2bbbf" />

Now test your manual configuration web01-> docker01.

# Deliverable 8:
Provide a screenshot showing the passwordless login.

<img width="1326" height="1348" alt="image" src="https://github.com/user-attachments/assets/535e0124-fdce-4b83-aa90-e541db380f35" />

Modify your secure-ssh.sh script to do the following:

Using a passed parameter for username, such as ./secure-ssh.sh testuser12, create a passwordless user such that the user with the associated private key on web01 can log in without a password. 

<img width="1158" height="132" alt="image" src="https://github.com/user-attachments/assets/60eb3592-720f-4247-a3ff-198a445ba450" />

<img width="1250" height="988" alt="image" src="https://github.com/user-attachments/assets/e2103297-fd5a-466a-b940-818bc32ed250" />

***

# Key Takeaways: 

* SSH key authentication allows login without passwords using a private/public key pair.

* The public key goes on the server (authorized_keys).

* The private key stays on the client (ex: web01) and is never shared.

* Git works best when managing actual configuration files and scripts instead of just documentation.

* Personal Access Tokens are mandatory for git push actions on GitHub, as traditional password authentication has been discontinued.

* Using the add → commit → push and pull steps ensures repositories remain up to date across multiple systems.

* SSH key authentication enhances security over passwords and can be fully scripted for automation.