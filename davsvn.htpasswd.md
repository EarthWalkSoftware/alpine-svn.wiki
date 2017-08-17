
Refer to the [htpasswd](https://httpd.apache.org/docs/current/programs/htpasswd.html) documentation for how to configure the davsvn.htpasswd file.

**Adding / Modifying a User Entry**

The following command will add a new, or modify a current, user in the current *davsvn.htpasswd* file located in */etc/apache2/conf.d*

    htpasswd /etc/apache2/conf.d/davsvn.htpasswd username  

You will be prompted to (silently) enter the password. Use the **-c** flag with **htpasswd** to delete the current referenced *davsvn.htpasswd* file and create a new one.

**Deleting a User Entry**

The following command will **delete** a user from the *davsvn.htpasswd* file

    htpasswd -D /etc/apache2/conf.d/davsvn.htpasswd username
