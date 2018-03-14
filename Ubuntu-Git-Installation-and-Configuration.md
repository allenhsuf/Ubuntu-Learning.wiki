Git installation and configuration step on Ubuntu are shown in down below.

# Step 1
With the apt-get command, it is the commonly and simply way to install Git on Ubuntu.
However, the default version of Git is usually very old, therefore, we need to add **git-core PPA** to apt-get repository.
After that, we can install the newest version of Git.

The several steps by:

`$ sudo add-apt-repository ppa:git-core/ppa`

`$ sudo apt-get update`

`$ sudo apt-get install git`

# Step 2
If there is not any error message, then we can check the version of Git.

`$ git --version`

# Step 3
Then, we should config the user name and user mail for Git.

> For example:

> The user name is "AllenHsu"

> The user email is "allen.hsu.f@gmail.com"

`$ git config --global user.name "AllenHsu"`

`$ # git config --global user.email "allen.hsu.f@email.com"`

# Step 4
To confirm your successful configurations.

Use the parameter --list:

`# git config --list`

After that, you would see the messages like as:

    user.email=allen.hsu.f@gmail.com

    user.name=AllenHsu

    color.ui=auto

