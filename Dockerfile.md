The **Dockerfile** contains instructions used by the *docker build* command to create the **alpine-svn** image file, which is then used to construct a run-time container from the imbedded instructions. 

The following steps are performed in the file:

1. The **FROM** instruction with the **alpine** argument is used to initialize a new image build using the latest **Alpine Linux** base image;

2. The **VOLUME** instruction is used to set-up the creation of the **/svn** mount-point;

3. The **ENV** instruction is used to set-up the creation of the **SVN_ROOT** environment variable and set the value to the **/svn** mount-point.
**Note**: if no **/svn** mount-point is declared when the container is created, **SVN_ROOT** will be set to the image's **/svn** folder.

4. The **RUN** instruction is used to set-up the 
   + addition of packages from the **Alpine Linux** repository to the image file. Refer to [What the Container Contains](https://github.com/EarthWalkSoftware/alpine-svn/wiki/What-the-Container-Contains) for details;
   + creation of a */run/apache2* folder on the container;

5. The **COPY** instruction is used to set-up a copy of the
   + **vh-davsvn.conf** file to the container's **/etc/apache/conf.d** folder;
   + **davsvn-htpasswd** file to the container's **/etc/apache/conf.d** folder;
   + **run.sh** script to the container's root folder (**/**);

6. The **RUN** instruction is set-up to modify the permissions on the **run.sh** file;

7. The **EXPOSE** instruction is set-up to allow port 80 to be used for network connection;

8. The **CMD** instruction is set-up to run the **run.sh** script after constructing the container.
 
