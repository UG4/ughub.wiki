# Installation
The following paragraphs will explain how to obtain and install ughub.

## Prerequisites
### Python
ughub requires _**Python**_ 2.x to run, recommended is Python 2.7. Please make sure that python is installed by executing the following command:

    python --version

If it is not yet installed, please do one of the following:

As a Linux user, use your package manager to install it, e.g.:

    sudo apt-get install python

Mac and Windows users can download an installer from  
https://www.python.org/downloads/release/python-2710/

### Git
Please also make sure that _**git**_ is installed on your system and that it can be invoked from your terminal or shell.

### Terminal / Shell
Mac-OSX and Linux users should be able to use their default terminal application to execute the commands below. For Windows users the use of the _**Windows PowerShell**_ is recommended. While ughub runs with the default shell too, the commands given below to set everything up may not.

##Downloading ughub
Please clone the github repository, e.g. by executing the following commands:

    cd $HOME
    git clone https://github.com/UG4/ughub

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

If you choose to edit your PATH variable, please make sure to reload your .bash_profile or .bashrc files, e.g.:

    source $HOME/.bash_profile


# First steps
ughub serves as a package management tool for the UG4 simulation framework. Use the following command to get some help on ughub's usage:

    ughub help

One typically starts by creating a directory into which all UG4 related packages shall be installed (again, the exact path is arbitrary):

    cd $HOME
    mkdir ug4

Now we can initialize this directory for usage with ughub:

    cd $HOME/ug4
    ughub init

This creates a local CMakeLists.txt file and creates a hidden folder '.ughub' in which package-sources are maintained. All further calls to ughub from within the directory tree located at $HOME/ug4 will now relate to this main directory.  
To view a list of available packages, execute

    ughub listpackages

Which and how many packages are displayed depends on the registered package-sources. To view all registered sources execute

    ughub listsources

To install a package, simply execute ughub install with one or more of the available packages:

    ughub install ConvectionDiffusion

Dependent packages will now be automatically installed.

In order to add new package-sources, ughub provides the command 'addsource'. Theoretically, anybody can create new package-sources and host them e.g. on github. UG4's public package-source is hosted at

https://github.com/UG4/ug4-packages

Feel free to clone it, to add your publicly available packages and to place a merge request.

# Compilation of UG4

## Prerequisites
In order to build UG4, you'll need a C++ compiler (e.g. g++ or clang) and cmake.

## Preparations
Before compiling UG4, please add the following line to your $HOME/.bashrc or $HOME/.bash_profile file:

    source $HOME/ug4/ugcore/scripts/shell/ugbash

and reload your .bashrc or .bash_profile files, e.g.:

    source $HOME/.bash_profile

## Configuring and building
First create a build directory:

    cd $HOME/ug4
    mkdir build
    cd build

Now run cmake:

    cmake ..

In order to activate an installed plugin, specify the cmake option -DPLUGIN_NAME=ON:

    cmake -DConvectionDiffusion=ON ..

You may also activate or deactivate all installed plugins at once:

    cmake -DENABLE_ALL_PLUGINS=ON ..
    cmake -DDISABLE_ALL_PLUGINS=ON ..

Some options speed up compilation considerably. E.g. if you only consider problems in two and three dimensional space and only need scalar matrix coefficients, you may use the following cmake options:

    cmake -DDIM="2;3" -DCPU=1 ..

Once everything is prepared, call make to build UG4:

    make -j2
