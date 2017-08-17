The **Dockerfile** contains instructions used by the *docker build* command to create the **alpine-svn** image file. The following steps which are performed:

1. The **FROM** instruction is executed with the **alpine** argument to initialize a new image build using the latest alpine base image;

2. Declares the **/svn** mount-point with the **VOLUME** instruction;

3. 
