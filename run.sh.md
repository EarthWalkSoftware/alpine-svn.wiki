The **run.sh** ash shell script performs the following steps:

1. creates a *new* repository if the **SVN_REPO** environment variable is set;
2. tests for a *template* folder in the current **/svn** path and, if not found, creates one with the following folders
    + **tags**
    + **branches**
    + **trunk**
3. if both **SVN_USER** and **SVN_PASS** environment variables are set, add them to the *davsvn.htpasswd* file; and
4. if **SVN_HTML** is set, **and** the folder contains an *index.html*, it is copied to the default web page.

The script exits after starting the apache server.
