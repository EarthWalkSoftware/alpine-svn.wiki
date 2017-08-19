### Customizing alpine-svn  

*Customizing* **alpine-svn** refers to the act of changing the *configuration files* in the source prior to building the docker image.

*Modifying* **alpine-svn** refers to the act of changing the *source code sequence and/or the configuration files* prior to building the docker image.  

This section is about *customizing* **alpine-svn** only.

In the following discussion, **/dev** is the folder on your development which will hold the folder containing the **alpine-svn** source.

***

#### Get a copy of alpine-svn

The first step is to get a copy of the source of [alpine-svn](https://github.com/EarthWalkSoftware/alpine-svn/tree/master) from the [GitHub](https://github.com) repository.

1. Change to your local development folder  

    cd /dev  

2. Clone the *alpine-svn.git* file into the **/dev** folder  

    git clone https://github.com/EarthWalkSoftware/alpine-svn.git  

3. A new folder has been created named alpine-svn containing all of the files needed to create a new version of the project.

    cd alpine-svn

***
