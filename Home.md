# EarthWalkSoftware/alpine-svn

### Alpine Linux + Subversion + Apache 2 + WebDav

Subversion via an Apache2 server running apache2-webdav in a very small Alpine Linux docker-container.

_____________________

#### Get the latest docker image from Docker Hub: 

  https://hub.docker.com/r/earthwalksoftware/alpine-svn/.

_____________________

The following pages are available:

+ [Download, Install and Configure](https://github.com/EarthWalkSoftware/alpine-svn/wiki/Download,-Install-and-Configure)

+ [GitHub Versioning](https://github.com/EarthWalkSoftware/alpine-svn/wiki/GitHub-Repository-Versioning)

+ [Alpine Linux as a Docker Container](https://github.com/EarthWalkSoftware/alpine-svn/wiki/Alpine-Linux-as-a-Docker-Container)

+ [What the Container Contains](https://github.com/EarthWalkSoftware/alpine-svn/wiki/What-the-Container-Contains)

    + [davsvn.htpasswd](https://github.com/EarthWalkSoftware/alpine-svn/wiki/davsvn.htpasswd) - user authorization file.

    + [vh-davsvn.conf](https://github.com/EarthWalkSoftware/alpine-svn/wiki/davsvn.conf) - **webdav** configuration file.

    + [Dockerfile](https://github.com/EarthWalkSoftware/alpine-svn/wiki/Dockerfile)
      Sets up the system, downloads and installs softer, then starts the **run.sh** script

    + [run.sh](https://github.com/EarthWalkSoftware/alpine-svn/wiki/run.sh)
      Sets up the run-time environment, copies data files, and starts the apache2 web server

+ [Open Source Initiatvie (OSI) Academic Free License v. 3.0](https://github.com/EarthWalkSoftware/alpine-svn/wiki/License)
