### External Software

In addition to the core applications loaded with the Alpine Linux base image, the following software is loaded from the Alpine Linux repositories:

+ [apache2](https://en.wikipedia.org/wiki/Apache_HTTP_Server) - The Apache Web Server.

    + apache2-utils - contains apache2 utilities, such as *htpasswd*.

    + [apache2-webdav](http://www.webdav.org/) - "Web-based Distributed Authoring and Versioning".

    + [mod-dav_svn](http://www.webdav.org/mod_dav/) - Provides WebDav capabilities to the Apache server.

+ [subversion](https://subversion.apache.org/) - an open source version control system. 

### Scripts

The following custom ash (Alpine shell) script is loaded:

+ [run.sh]()
    Sets up the run-time environment, copies data files, and starts the apache2 web server

The following data files are contained copied to the container folder **/etc/apche2/conf.d**:

+ [davsvn.htpasswd]() - user authorization file.

    Contains a single user: username=*guest*, password=*guest*

+ [vh-davsvn.conf]() - webdav configuration file.

