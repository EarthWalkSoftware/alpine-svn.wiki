The **Dockerfile** contains instructions used by the *docker build* command to create the **alpine-svn** image file. The following steps are performed:

1. The **FROM** instruction is executed with the **alpine** argument to initialize a new image build using the latest alpine base image;

2. Declares the **/svn** mount-point with the **VOLUME** instruction;

3. Declares the **SVN_ROOT** environment variable with the **ENV** instruction and sets it to the **/svn** mount-point.  
Note: that if no **/svn** mount-point is declared at run time, **SVN_ROOT** will be set to **/svn**.

4. Sets-up and processes 2 **RUN** instructions to:  
   + install packages from the alpine repository. Refer to [What the Container Contains](https://github.com/EarthWalkSoftware/alpine-svn/wiki/What-the-Container-Contains) for details;
   + create a */run/apache* folder;

5. Sets-up and processes 3 **COPY** instructions to:
   + Copy the vh-davsvn.conf file to the container's /etc/apache/conf.d folder;
   + copy the davsvn-htpasswd file to the container's /etc/apache/conf.d folder;
   + copy the **run.sh** script to the container's root folder (**/**);

6. Sets-up and processes a **RUN** instruction to modify the permissions on the **run.sh** file;

7. Exposes the Linux port 80 using the EXPOSE instruction to allow port 80 to be used for network connection;

8. Starts the **run.sh** script using the CMD instruction before exiting.
 
