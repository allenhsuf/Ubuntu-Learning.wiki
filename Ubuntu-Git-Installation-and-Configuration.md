Git installation and configuration step on Ubuntu are shown in down below.

With the apt-get command, it is the commonly and simply way to install Git on Ubuntu.
However, the default version of Git is usually very old, therefore, we need to add git-core PPA to apt-get repository.
After that, we can install the newest version of Git.
The several steps by:
`$ sudo add-apt-repository ppa:git-core/ppa
$ sudo apt-get update
$ sudo apt-get install git`