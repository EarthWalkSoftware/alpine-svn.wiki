The run.sh ash shell script contains logic to

+ create a new repository if the SVN_REPO environment variable is set;
+ test for a template folder in the current /SVN path and, if not found, create one with the following folders
    + tags
    + branches
    + trunk
+ if the SVN_USER and SVN_PASS environment variables are set, a new user is added to the davsvn.htpasswd file;
+ if SVN_HTML is set, and the folder contains an index.html, it is copied to the default web page

The script exits after starting the apache server.
