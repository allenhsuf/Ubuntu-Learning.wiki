Git installation and configuration step on Ubuntu are shown in down below.

## Step 1
With the apt-get command, it is the commonly and simply way to install Git on Ubuntu.
However, the default version of Git is usually very old, therefore, we need to add **git-core PPA** to apt-get repository.
After that, we can install the newest version of Git.

The several steps by:

`$ sudo add-apt-repository ppa:git-core/ppa`

`$ sudo apt-get update`

`$ sudo apt-get install git`

## Step 2
If there is not any error message, then we can check the version of Git.

`$ git --version`

## Step 3
Then, we should config the user name and user mail for Git.

> For example:

> The user name is "AllenHsu"

> The user email is "allen.hsu.f@gmail.com"

`$ git config --global user.name "AllenHsu"`

`$ git config --global user.email "allen.hsu.f@email.com"`

## Step 4
To confirm your successful configurations.

Use the parameter --list:

`$ git config --list`

After that, you would see the messages like as:

    user.email=allen.hsu.f@gmail.com

    user.name=AllenHsu

    color.ui=auto


***
# Create a HelloWorld Repository

Now that the infrastructure is setup, lets create a HelloWorld repository to test out
the configuration.

## 1. Create a bare repository
Create the directory (always end with .git)

`$ sudo mkdir /home/repo/hellowrold.git`

`$ cd /home/repo/helloworld.git`


Initialize a bare repository

`$ sudo git --bare init`


Some meta-data

`$ echo "Hello World Repository. Testing system configuration" | sudo tee /home/repo/helloworld.git/description`

`$ echo "[gitweb]" | sudo tee -a /home/repo/helloworld.git/config`

`$ echo -e "\towner = \\"Rami Al-Ghanmi\\"" | sudo tee -a /home/repo/helloworld.git/config`


Fix ownership of repository

`$ sudo chown -R git:www-data /home/repo/helloworld.git`

## 2. Clone the repository, though empty, and add some code. Ignore the warning about cloning an empty repository.

`git clone git@$(hostname):/home/repo/helloworld.git`

`cd helloworld`

`wget https://raw.github.com/gist/3205222/HelloWorld.cpp`

`git add HelloWorld.cpp`

`git commit -m "Initial commit with HelloWorld in C++"`

`git push origin master`

***
# Fetch and Push Operations

Create your folder where prepares for fetching the files location.

`$ mkdir /your-work-path/projects`

Enter this folder

`$ cd ./projects`

And initial the git.

`$ git init`

Config your remote location of repository.

My username is allenhsu, and the repository is located in /var/git/allen_project.git.

`$ git remote add origin ssh://allenhsu@127.0.0.1/git/allen_project.git`

If you want to change the url, then you can used the following command down below

`$ git remote set-url ssh://allenhsu@ubuntu/hit/allen_project.git`

Fetch the files:??

`$ git fetch origin master`

Push the files:

`git add .`

`git commit -m "MESSAGE YOU WANT"`

`git push origin master`

   Related commands:
    * git log
    * git diff
    * git diff HEAD
    * git diff --cached
    * git diff --staged
    * git diff HEAD^ HEAD