# Enable HTTPS in Apache on Mac Yosemite

## Creating a self-signed SSL certificate
On your local development environment we are going to create a self-signed certificate. This certificate has no authority, and I will get a warning from my browser indicating this. However, there is no need to purchase a SSL certificate for local development. In a production environment you would submit the certificate request (csr) file to the certificate authority, who would then provide you with the SSL certificate.

So, let’s go ahead and create the self-signed certificate.

First off we’ll make a home for the new SSL files. I used /private/etc/apache2/ssl. Go change in to the new directory and run the following command.

`sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout localhost.key -out localhost.key.crt`

You will be prompted to enter information about your organization, as well as the common name, or fully qualified domain name (FQDN). Be sure that this matches the virtual host (or site) that you are setting up.

Your SSL files are now generated (localhost.key and localhost.key.crt) and you will you use them later in your apache config.

## Enable HTTPS in Apache

### Load mod_ssl
Sudo edit your main apache config file (/etc/apache2/httpd.conf) and uncomment the following:

`LoadModule ssl_module libexec/apache2/mod_ssl.so`

### Include httpd-ssl.conf File
While we still have the httpd.conf file open, we also need to uncomment the line that includes the httpd-ssl.conf file.

### Add VirtualHost to httpd-ssl.conf
The last step is to configure a new virtual host that is bound to port 443 (HTTPS). There is already a sample <VirtualHost> record in the httpd-ssl.conf file. I suggest you first remove it, or comment it all out, so that you can just paste in the necessary code at the bottom of the file.

### Declare VirtualHost
The first step is to declare a new virtual host using the <VirtualHost> directive.

`<VirtualHost *:443>`

### General Virtual Host Settings
Next, within the <VirtualHost> directive, we will declare some basic host settings:

DocumentRoot: absolute path to the webroot for the site
ServerName: the fully qualified domain name (FQDN)
ErrorLog: location of the error log
CustomLog: location of the access log

###Enable SSL
To enable the SSL engine in Apache we simply add set the setting to “on”

`#SSL Engine Switch
SSLEngine on`

Next, we need to give the location of the SSL files we created.
 
`#Server Certificate:
SSLCertificateFile "/private/etc/apache2/ssl/localhost.key.crt"
 
#Server Private Key:
SSLCertificateKeyFile "/private/etc/apache2/ssl/localhost.key"`


###SSL Engine Options
There are lots of options that you can (and should if you are setting up a production server) configure for the SSL Engine, including the supported ciphers and the ordering of the ciphers used. If you have been following any recent security news, you have probably heard of the PODDLE security flaw that uses a SSL 3.0 fallback vulnerability. To prevent any risk on a production server you must configure your server to use the latest version of TLS (1.3 as of this writing), and remove the support for teh older SSL version 2.0 and 3.0 protocols.

Protocols and ciphers -- oh my!

If you are confused about all of the protocols, ciphers, prioritization logic, etc. Then I would recommend that you read the Mozilla article on Server Side security and TLS. They offer some best practice configurations for production environments and various web servers; including: IIS, Apache and Nginx.

For our local development server, we are not going to worry about the protocols/ciphers and just simply add the following options.

`
#SSL Engine Options:
<FilesMatch "\.(cgi|shtml|phtml|php)$">
    SSLOptions +StdEnvVars
</FilesMatch>
<Directory "/Library/WebServer/CGI-Executables">
    SSLOptions +StdEnvVars
</Directory>
`

### Complete Virtual Host
Last, we need to close the <VirtualHost> directive. Our complete virtual host in the httpd-ssl.conf file should look like this:

`
<VirtualHost *:443>
DocumentRoot "/Users/Ramiro/Sites/nextnature/web"
ServerName localhost.nextnature.net
ErrorLog "/private/var/log/apache2/localhost.nextnature.net-error_log"
CustomLog "/private/var/log/apache2/localhost.nextnature.net-access_log" common

#SSL Engine Switch:
SSLEngine on

#Server Certificate:
SSLCertificateFile "/private/etc/apache2/ssl/localhost.nextnature.net.crt"

#Server Private Key:
SSLCertificateKeyFile "/private/etc/apache2/ssl/localhost.nextnature.net.key"

#SSL Engine Options:
<FilesMatch "\.(cgi|shtml|phtml|php)$">
SSLOptions +StdEnvVars
</FilesMatch>
<Directory "/Users/Ramiro/Sites">
    Options Indexes FollowSymLinks
    AllowOverride All
    Order allow,deny
    Allow from all
    Require all granted
</Directory>
</Virtualhost>
`

Hosts file
In case this is a new website, you should also modify your hosts file to direct the domain name to your local Apache web server. If you already had the domain configured in your hosts file, then you can skip this step.

The hosts file is located at: /etc/hosts

Note that the file does not have an extension. Let's open this up in nano.

1
2
$ cd /etc
$ sudo nano hosts
Then, add a new line for your website. I am using local.example.com.

1
127.0.0.1    local.example.com


