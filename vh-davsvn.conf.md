The **davsvn.conf** file is used to set-up the *apache 2* server to work properly with the subversion versioning system through *WebDav* and *mod_dav_svn*.

The contents of the file, and what the implications of a given setting value, are explained very well, if not verbosely, in the document at 
[SVN Server Configuration](http://svnbook.red-bean.com/en/1.7/svn.serverconfig.httpd.html), 
and won't be covered here.  A simple listing is provided to use as a reference when reviewing the documentation.

    LoadModule dav_svn_module /usr/lib/apache2/mod_dav_svn.so
    LoadModule authz_svn_module /usr/lib/apache2/mod_authz_svn.so
    
    <Location /svn>
        DAV svn
        SVNParentPath /svn
        SVNListParentPath on
        SVNAutoversioning on
        AuthType Basic
        AuthName "Subversion"
        AuthUserFile /etc/apache2/conf.d/davsvn.htpasswd
        Order deny,allow
        Require valid-user
    </Location>
