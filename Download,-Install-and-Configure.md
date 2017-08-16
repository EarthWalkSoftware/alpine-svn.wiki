
## Quick Start

 Running latest version (user=*guest* , password=*guest*):

    docker run -d -P --name=apache-svn earthwalksoftware/alpine-svn  

This will run *alpine-svn* in a container named **apache-svn**.  The subversion repositories will be in a folder (**/svn**) inside the container.  **No repository will be created** by this command (refer to *Manual Configuration*, below). 

The container may be accessed from the docker host at

   http://localhost/svn/reponame

and at the docker host IP address from external hosts.

---------------------
## Sections
 + [[Docker Image Versioning|docker-image-vers]]
 + Section 2
    + Section 2.1
 + Section 3

---------------------
## [Docker-Image-Versioning](#docker-image-vers)
The **default** version of the *alpine-svn* docker image is known as **latest**.  It will provide the latest (highest numbered) released image.

Other (*older*) versions of the *alpine-svn* docker image are available under the **Tags** selection at the top of the docker hub page.

The development version of the *alpine-svn* docker image will be tagged **dev**, and should not be trusted.

---------------------
## Accessing the Subversion Repository

The subversion repository may be accessed using all of the tools provided by the *Subversion* library.  

Access to the subversion system is provided on port **80** on the IP address of the docker host that the container is running under.  If port 80 is in use, another port can be specified using the **-p** docker flag.  **For example**,

   **-p 90:80**

will remap the external port 90 to the container port 80.

### Web Browser

**For example**, the repository **MyRepo** on the host hostname.com may be accessed using a web browser as follows

    http://hostname.com/svn/MyRepo

This will produce a listing of the **MyRepo** root folder on the host *hostname.com*.

To list all of the repositories stored in **/svn**,

    http://hostname.com/svn

This will produce a *Collection of Repositories* listing of the **MyRepo** root folder on the host *hostname.com*.

If the server was started on port **90**,

    http://hostname.com/svn:90/MyRepo

will work.

### Console Mode

 **Connect to the container from the docker host console**:

    docker exec -it apache-svn sh

When the connection has completed, a **\#** will appear, indicating that the console is connected to the container as *root*.

Refer to instructions in the Subversion manual at

   https://subversion.apache.org/docs/

or, easier (or just more familiar),

   http://svnbook.red-bean.com/

(Download if from here: http://svnbook.red-bean.com/en/1.7/svn-book.pdf)

---------------------
## Options  

All options are **CASE** sensitive, and, of course, **OPTIONAL**

There are 3 types of command-line options:
  - **Docker Run-time Options** (or flags)
  - **Mount-point (or Volume) Options**
  - **Environment Options**

---------------------
### Docker Options

 **-e Set Environment Variable**
sets a (container) environment value.
   **For example**,  *-e SVN_USER=jay*

 **-p Port map**
maps an external (docker host) port to an internal (container) port.
   **For example**,  *-p 90:80*

 **-v Volume mount-point**
mounts an external (docker host) directory to an internal (container) directory.  Any changes to the internal directory are recorded in the external directory.
   **For example**,  *-v /home/my/svn:/svn*

 **--name Set container run-time name**
creates a name to reference the container by.
   **For example**,  *--name=apache-svn*

---------------------
### Volume (Mount-Point) Options

  **/svn**
The path to the external (docker host) folder containing repositories.  

Should contain a *Template* folder; a default file will be created if one is not found (3 folders: *trunk*, *tags*, and *branches*)

  **Note**
If the **/svn** mountpoint is *not* provided, repositories will be stored in the *internal folder /svn* **INSIDE** the container (50 GB max.).

It will **NOT BE SAVED** if the container is *deleted*! However, it can be backed up by copying the container image (docker tag).

---------------------
### Environment Options
For information on how to set command-line environment options, refer to the Docker Options section (above).

 **SVN_REPO**
 The name of the repository to create, *if it does not exist*.

 **SVN_USER**
 The user name to **ADD** to the htpasswd authorization file (**Requires SVN_PASS**)

 **SVN_PASS**
 The user password to **ADD** to the htpasswd authorization file (**Requires SVN_USER**)

 **SVN_HTML**
 The path to a folder containing an *index.html* file to display if the server is accessed directly (http://localhost).

---------------------
## Manual Configuration
In situations where it would not be prudent to start the container revealing an user name / password in the command-line, or where security is of high concern, the following procedures can be used to set-up *authorized users* and *repositories*.

In the following, it is assumed that the container was created and started as follows:

    docker run -d -P --name=apache-svn -v /home/myhome/svn:/svn earthwalksoftware/alpine-svn

 **Connect to the container from the docker host console**:

    docker exec -it apache-svn sh

 When the connection has completed, a **\#** will appear, indicating that the console is connected to the container as *root*.

 **Create a new repository**

Refer to the instructions in the subversion manual at  

  http://svnbook.red-bean.com/en/1.7/svn.reposadmin.create.html  

Basically, the following will work to create a *new* repository named **myrepo**:  

    svnadmin create /svn/myrepo

**Add / modify an authorized user**

Refer to the instructions on the **Apache htpasswd** web page at

    https://httpd.apache.org/docs/current/programs/htpasswd.html

The following command will add a new, or modify a current, user in the current *davsvn.htpasswd* file located in */etc/apache2/conf.d*

    htpasswd /etc/apache2/conf.d/davsvn.htpasswd username  

You will be prompted to (silently) enter the password. Use the **-c** flag with *htpasswd* to delete the current referenced *davsvn.htpasswd* file and create a new one.

**Add template folders to a newly created repository (Optional)**

The following operation should work either from within the container, or from the docker host console

    svn import -m "Template import" /svn/Template/ http://localhost/svn/myrepo

and at the docker host IP address and port from external hosts.

#### Restart the apache2 server
To restart the *apache2* server without re-creating the docker container or using the docker *restart* command, enter the following command in the **alpine-svn** docker container console

    kill -HUP $(ps -o pid,user,comm a | grep httpd | grep root | awk '{print $1}')

---------------------
## Running alpine-svn

 1. Start with *default* options

    docker run -d -P --name=apache-svn -v /home/myhome/svn:/svn earthwalksoftware/alpine-svn

 2. With access on port **90**

    docker run -d -P -p 90:80 --name=apache-svn -v /home/myhome/svn:/svn earthwalksoftware/alpine-svn

 3. Create a new repository, if it does not exist

    docker run -d -P  --name=apache-svn -e SVN_REPO=newrepo -v /home/myhome/svn:/svn earthwalksoftware/alpine-svn

 4. Create a new user

    docker run -d -P  --name=apache-svn  -e SVN_USER=username -e SVN_PASS=1234 -v /home/myhome/svn:/svn earthwalksoftware/alpine-svn

 5. Creating a new repository and a new user

    docker run -d -P --name=apache-svn -e SVN_USER=username -e SVN_PASS=1234 -v /home/myhome/svn:/svn earthwalksoftware/alpine-svn

---------------------
### Attribution
 **EarthWalkSoftware/alpine-svn** is based on [Pikado/alpine-svn](https://hub.docker.com/r/pikado/alpine-svn), original work by [Pika Do](https://github.com/pikado?tab=repositories).

---------------------
by Jay Wheeler, EarthWalk Software.
2017-08-16
