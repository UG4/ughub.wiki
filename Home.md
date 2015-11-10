# Installation
The following paragraphs will explain how to obtain and install ughub.

## Prerequisites
### Python
ughub requires _**Python**_ 2.x to run, recommended is Python 2.7. Please make sure that python is installed by executing the following command:
    python2 --version

If it is not yet installed, please do one of the following:

As a Linux user, use your package manager to install it, e.g.:
    sudo apt-get install python

Mac and Windows users can download an installer from
https://www.python.org/downloads/release/python-2710/

### Git
Please also make sure that _**git**_ is installed on your system.


##Downloading ughub (Mac-OSX, Linux)
Please clone the github repository, e.g. by executing the following commands:
    cd $HOME
    git clone github/ug4/ughub.git

This will download ughub to _$HOME/ughub_. You may of course clone the repository to any other location. Simply replace _$HOME/ughub_ with your path for the remainder of this introduction.

Please make sure to update your ughub installation from time to time by executing
    cd $HOME/ughub
    git pull


## Installing ughub (Mac-OSX, Linux)
ughub should run out of the box. However, in order to execute it from any path, you should either edit your PATH environment variable by adding the following line to your $HOME/.bash_profile or $HOME/.bashrc file
    export PATH=$PATH:$HOME/ughub

or create a link to $HOME/ughub/ughub from within a path which is already contained in your PATH variable, e.g., like this
    cd $HOME/bin
    ln -s $HOME/ughub/ughub ughub

If you choose to edit your PATH variable, please make sure to reload your .bash_profile or .bashrc files:
    source $HOME/.bash_profile (or source $HOME/.bashrc)


# First steps
ughub serves as a package management tool for the UG4 simulation framework.