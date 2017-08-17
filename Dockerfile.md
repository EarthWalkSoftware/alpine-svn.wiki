The **Dockerfile** contains instructions used by the *docker build* command to create the **alpine-svn** image file. The following steps are performed:

1. The **FROM** instruction is executed with the **alpine** argument to initialize a new image build using the latest alpine base image;

2. Declares the **/svn** mount-point with the **VOLUME** instruction;

3. Declares the **SVN_ROOT** environment variable with the **ENV** instruction and sets it to the **/svn** mount-point.  
Note: that if no **/svn** mount-point is declared at run time, **SVN_ROOT** will be set to **/svn**.

4. 
