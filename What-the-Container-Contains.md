### External Software

In addition to the core applications loaded with the Alpine Linux base image, the following software is loaded from the Alpine Linux repositories:

+ [apache2](https://en.wikipedia.org/wiki/Apache_HTTP_Server) - The Apache Web Server.

    + apache2-utils - contains apache2 utilities, such as *htpasswd*.

    + [apache2-webdav](http://www.webdav.org/) - "Web-based Distributed Authoring and Versioning".

+ [subversion](https://subversion.apache.org/) - an open source version control system. 

    + [mod_dav_svn](http://www.webdav.org/mod_dav/) - Provides an Apache interface, via apache2-webdav, to the subversion version control system.

### Data Initalization Files

The following data files are copied to the container folder **/etc/apche2/conf.d**:

+ [davsvn.htpasswd](https://github.com/EarthWalkSoftware/alpine-svn/wiki/davsvn.htpasswd) - user authorization file.

    Contains a single user: username=*guest*, password=*guest*

+ [vh-davsvn.conf](https://github.com/EarthWalkSoftware/alpine-svn/wiki/davsvn.conf) - **webdav** configuration file.

### Scripts

The following custom *ash* (Alpine shell) script is loaded:

+ [Dockerfile](https://github.com/EarthWalkSoftware/alpine-svn/wiki/Dockerfile)
    Sets up the system, downloads and installs softer, then starts the **run.sh** script

+ [run.sh](https://github.com/EarthWalkSoftware/alpine-svn/wiki/run.sh)
    Sets up the run-time environment, copies data files, and starts the apache2 web server
