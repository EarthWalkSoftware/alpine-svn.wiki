## Overview of alpine-svn

This document gives an overview of how to install, configure and run the alpine-svn container. For more in depth details, visit (still under construction)

#### EarthWalkSoftware/alpine-svn on GitHub

#### https://github.com/EarthWalkSoftware/alpine-svn

---------------------
### Quick Start

 Run latest version (user=guest , password=guest)

      docker run -d -P --name=apache-svn earthwalksoftware/alpine-svn  

This will run subversion in a container named apache-svn.  The subversion repositories will be in a folder (/svn) inside the container.  The container may be accessed from the docker host at

   `http://localhost/svn/reponame`

and at the docker host IP address from external hosts.

---------------------
### Docker Image Versioning
The (default) version of the alpine-svn docker image is known as **latest**.  It will provide the latest (highest numbered) released image.

Other (older) versions of the alpine-svn docker image are available under the **Tags** selection at the top of the docker hub page.

The development version of the alpine-svn docker image will be tagged **dev**, and should not be trusted.

---------------------
### Access the Subversion Repository

The subversion repository can be accessed using all of the tools provided by the Subversion library.  

Access to the subversion system is provided on port 80 on the IP address of the docker host that the container is running under.  If port 80 is in use, another port can be specified using the -p docker flag.  For example,

   -p 90:80  

will remap the external (to the container) port 90 to the container port 80.

#### Web Browser

For example, to access the repository MyRepo on the host hostname.com using a web browser,

http://hostname.com/svn/MyRepo

will give a listing of the MyRepo root folder.  If the server was started on port 90,

http://hostname.com/svn:90/MyRepo

will work.

#### Console Mode

Refer to instructions in the Subversion manual at

https://subversion.apache.org/docs/

or, easier (or just more familiar),

http://svnbook.red-bean.com/

(Download if from here: http://svnbook.red-bean.com/en/1.7/svn-book.pdf)

---------------------
## Options  
All options are CASE sensitive, and, of course, OPTIONAL

There are 3 types of command-line options:
  - Docker run-time options (or flags)
  - Mount-point (or Volume) Options
  - Environment Options

---------------------
### Docker Options

 #### -e Set Environment Variable
  sets a (container) environment value.
    For example,  -e SVN_USER=jay

 #### -p Port map
 maps an external (docker host) port to an internal (container) port.
    For example,  -p 90:80

 #### -v Volume mount-point
 mounts an external (docker host) directory to an internal (container) directory.  Any changes to the 
 internal directory are recorded in the external directory.
    For example,  -v /home/my/svn:/svn

 #### --name Set container run-time name
 Creates a name to reference the container by.
    For example,  --name=apache-svn

---------------------
### Volume (Mount-Point) Options

  #### /svn  

  The path to the external (docker host) folder containing repositories.  

  Should contain a Template folder; a default file will be created if not present (3 folders: trunk, tags, branches)

  #### Note  

  if the /svn mountpoint is not provided, repositories will be stored in the internal folder /svn INSIDE the container (50 GB max.).

  It will NOT BE SAVED if the container is deleted! However, it can be backed up by copying the container image (docker tag).

---------------------
### Environment Options
For information on how to set command-line environment options, refer to the Docker Options section (above).

 #### SVN_REPO  
 The name of the repository to create, if it does not exist.
 #### SVN_USER  
 The user name to ADD to the auth-file (REQUIRES SVN_PASS)
 #### SVN_PASS  
 The user password to ADD to the auth-file (REQUIRES SVN_USER)
 #### SVN_HTML  
 The path to the folder containing an index.html file to display if the server is accessed directly (http://localhost).

---------------------
## Manual Configuration
In situations where it would not be prudent to start the container revealing an user name / password in the command-line, or where security is of high concern, the following procedures can be used to set-up authorized users and repositories.

In the following, it is assumed that the following command was used to create and start the container

docker run -d -P --name=apache-svn -v /home/myhome/svn:/svn earthwalksoftware/alpine-svn

 ### Connect to the container from the docker host console

    docker exec -it apache-svn sh

 When the connection is complete, a \# will appear, indicating that the console is connected to the container as root.

#### Create a new repository
Refer to the instructions in the subversion manual at  

http://svnbook.red-bean.com/en/1.7/svn.reposadmin.create.html  

Basically, the following will work to create a new repository:  

        svnadmin create /svn/myrepo

#### Add / modify an authorized user
Refer to the instructions on the Apache htpasswd web page at

https://httpd.apache.org/docs/current/programs/htpasswd.html

The following command will add a new user or modify a current user in the current davsvn.htpasswd file located in /etc/apache2/conf.d

    htpasswd /etc/apache2/conf.d/davsvn.htpasswd username  

You will be prompted to (silently) enter the password. Use the -c flag with htpasswd to delete the current referenced davsvn.htpasswd file and create a new one.

#### (optional) Add template folders to a newly created repository
The following operation should work either from within the container, from the docker host console

    svn import -m "Template import" /svn/Template/ http://localhost/svn/myrepo

and at the docker host IP address and port from external hosts.

#### Restart the apache2 server
To restart the apache2 server without re-creating the container or using the docker restart command, enter the following command in the alpine-svn container console

   kill -HUP $(ps -o pid,user,comm a | grep httpd | grep root | awk '{print $1}')

---------------------
## Running alpine-svn

 #### 1. Start with default options

         docker run -d -P --name=apache-svn -v /home/myhome/svn:/svn earthwalksoftware/alpine-svn

#### 2. With access on port 90

         docker run -d -P -p 90:80 --name=apache-svn -v /home/myhome/svn:/svn earthwalksoftware/alpine-svn

#### 3. Create a new repository, if it does not exist

         docker run -d -P  --name=apache-svn -e SVN_REPO=newrepo -v /home/myhome/svn:/svn earthwalksoftware/alpine-svn

#### 4. Create a new user

         docker run -d -P  --name=apache-svn  -e SVN_USER=username -e SVN_PASS=1234 -v /home/myhome/svn:/svn earthwalksoftware/alpine-svn

#### 5. Creating a new repository and a new user

         docker run -d -P --name=apache-svn -e SVN_USER=username -e SVN_PASS=1234 -v /home/myhome/svn:/svn earthwalksoftware/alpine-svn

---------------------
### Customizing
If you wish to customize the code for your own needs, or just to learn from this example, visit 

#### EarthWalkSoftware/alpine-svn on GitHub

#### https://github.com/EarthWalkSoftware/alpine-svn

---------------------
### Attribution
 Based on original work by Pika Do
 #### https://github.com/pikado?tab=repositories
 #### https://hub.docker.com/r/pikado/alpine-svn

---------------------
by Jay Wheeler, EarthWalk Software.
2017-08-15
