Welcome to the healthyweb wiki!
\
**SERVER AND APPLICATION SETUP**

1) Install and configure webserver \
a) Lighttpd \
  $ `sudo apt install libgamin0` \
  $ `sudo apt-get install lighttpd` \
  $ `sudo lighty-enable-mod cgi` \
  $ `service lighttpd force-reload` \
OR \
b) Apache2 \
  $ `sudo apt install apache2` \
  $ `sudo a2enmod cgid` \
  $ `systemctl restart apache2` \
\
Change loghttpd port 80 to 2000 \
  $ `sudo nano '/etc/lighttpd/lighttpd.conf'` \
Change  \
    server.port = 80 \
To \
    server.port = 2000 \
\
\
ii) Create directory for application \
 $ `sudo mkdir /var/www/html/docs` \
 $ `sudo chmod -R a+rwx /var/www/html/docs` \
\
\
iii) TO CUSTOMIZE APPLICATION THEME \
  Create CSS file with application name (eg. `healthyweb.css`) and update CSS parameters \
  $ `sudo mkdir /var/www/html/css` \
  $ `sudo nano /var/www/html/css/healthyweb.css` \
  (or other css depending on application name) \
\
The default CSS used in application for Ubuntu 22.04 is \
   `https://bitnepal.safiur.com.np/healthyweb/Ubuntu22.04/style.txt` \
\
Sample CSS for web application \
   `https://bitnepal.safiur.com.np/healthyweb/healthyweb.css` \
\
\
iv) Download and Install healthyweb web application \
  $ `sudo add-apt-repository ppa:gambas-team/gambas3` \
  $ `sudo apt install gdebi gambas3-scripter facter numconv locales net-tools openssl bsdgames python3-num2words gnuplot-nox pspp datamash python3-matplotlib wput  wget sqlite3 curl poppler-utils wkhtmltopdf qpdf qrencode links txt2html html2text imagemagick tar gzip p7zip-full unzip zip dcmtk` \
  $ `sudo apt install gambas3-gb-form-stock`  

\
  $ `wget https://bitnepal.safiur.com.np/healthyweb/Ubuntu22.04/gambas3-gb-web-gui_3.19.6-0ubuntu1_all.deb` \
  $ `wget https://bitnepal.safiur.com.np/healthyweb/Ubuntu22.04/healthyweb_0.6.0-0ubuntu1_all.deb` \
\
  $ `sudo gdebi gambas3-gb-web-gui_3.19.6-0ubuntu1_all.deb` \
  $ `sudo gdebi healthyweb_0.6.0-0ubuntu1_all.deb` \
\
\
v) Create symlink to executable \
   $ `sudo ln -s /usr/bin/healthyweb /usr/lib/cgi-bin/healthyweb` \
\
\
vi) Direct your client browser to `http://<ip>/cgi-bin/healthyweb`


\
\
**TO UPDATE EXISTING APPLICATION**
\
$ `rm -r newfolder` \
$ `mkdir newfolder` \
$ `cd newfolder` \
$ `cp /etc/healthyweb/Logo.JPG .` \
$ `cp /etc/healthyweb/header-logo.png .` \
$ `cp /etc/healthyweb/appsettings.conf .` \
$ `wget https://bitnepal.safiur.com.np/healthyweb/Ubuntu22.04/gambas3-gb-web-gui_3.19.6-0ubuntu1_all.deb` \
$ `wget https://bitnepal.safiur.com.np/healthyweb/Ubuntu22.04/healthyweb_0.6.0-0ubuntu1_all.deb` \
\
$ `sudo gdebi healthyweb_0.6.0-0ubuntu1_all.deb` \
$ `sudo gdebi gambas3-gb-web-gui_3.19.6-0ubuntu1_all.deb` \
$ `sudo cp Logo.JPG /etc/healthyweb/Logo.JPG` \
$ `sudo cp header-logo.png /etc/healthyweb/header-logo.png` \
$ `sudo cp appsettings.conf /etc/healthyweb/appsettings.conf` \
\
\
\
================================= OPTIONAL ============================================
\
**To Redirect webpage** \
$ `sudo nano /var/www/html/index.html`
\
Copy and paste following and save 
```
<!DOCTYPE html>
<html>
   <head>
      <title>HTML Meta Tag</title>
      <meta http-equiv = "refresh" content = "2; url = http://<public IP>/cgi-bin/healthyweb" />
   </head>
   <body>
      <p><b>New Hospital</b></p>
   <p> Redirecting to Patient page. Please wait . . . </p>
   </body>
</html>
```
\
\
**Allow Cross domain request in apache2** 
\
$ `sudo a2enmod headers` \
\
$ `sudo nano /etc/apache2/apache2.conf` \
\
Change to look as 
```
<Directory /var/www/>
	Options Indexes FollowSymLinks
	AllowOverride None
	Require all granted
	Header set Access-Control-Allow-Origin "*"
</Directory>
```

\
\
**Enable SSL in Apache2**
\
$ `sudo apt install ssl-cert` \
$ `sudo make-ssl-cert generate-default-snakeoil --force-overwrite` \
\
Enable ssl modules \
$ `sudo a2ensite default-ssl` \
$ `sudo a2enmod ssl` \
$ `systemctl reload apache2` 

\
\
**Install Mozilla's pdf.js**
1) Get files and copy to Document Root \
   $ `wget https://github.com/mozilla/pdf.js/releases/download/v2.13.216/pdfjs-2.13.216-dist.zip` \
   $ `unzip pdfjs-2.13.216-dist.zip -d pdfjs` \
   $ `sudo cp -a pdfjs /var/www/html` 

\
2) Edit appsettings.conf and add Viewer path \
   $ `sudo nano /etc/healthyweb/appsettings.conf` 
```
   [Application]
   PDFViewer="pdfjs/web/viewer.html"
``` 
 
\
\
**Increase web application Timeout on inactive**
1) ALter apace2 setting \
$ `sudo nano /etc/apache2/apache2.conf` \
Change \
    `Timeout 300` \
To \
    `Timeout 1500` \
\
$ `systemctl restart apache2` 

\
2) Change application settings\
$ `sudo nano /etc/healthyweb/appsettings.conf`
```
[Application]
SessionTimeOut="1500"
```


**Camus Video chat setup**
\
a) Install camus (for video chat) \
$ `sudo snap install camus` 

\
b) Apache2 Reverse proxy (for camus)
1) Enable modules \
$ `sudo a2enmod proxy` \
$ `sudo a2enmod proxy_http` \
$ `sudo a2enmod rewrite` \
$ `sudo a2enmod proxy_wstunnel` \
$ `sudo a2enmod proxy_balancer`

\
c) Listen to port 81 \
$ `sudo nano '/etc/apache2/ports.conf'` \
and add 
```
Listen 81
```

\
d) Set up reverse proxy to 127.0.0.1:5000 \
$ `sudo nano /etc/apache2/sites-available/000-default.conf` \
and add
```
<VirtualHost *:81>
  ServerName localhost
  ProxyPreserveHost On
  DocumentRoot /var/www/html
  
  RewriteEngine On
  RewriteCond %{HTTP:Upgrade} =websocket [NC]
  RewriteRule ^/room/(.*)/ws    ws://127.0.0.1:5000/room/$1/ws [P,L]
  
  ProxyPass / http://127.0.0.1:5000/ 
  ProxyPassReverse / http://127.0.0.1:5000/
  
  SSLEngine on
  SSLCertificateFile	/etc/ssl/certs/ssl-cert-snakeoil.pem
  SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
</VirtualHost>
```

\
e) Restart \
$ `systemctl restart apache2`

\
f) Set TURN server \
$ `sudo snap set camus turn.port=staticauth.openrelay.metered.ca:443?transport=tcp turn.static-auth-secret=openrelayprojectsecret` 

\
Get Configuration \
 $ `sudo snap get camus turn` 

\
OR

\
g) Use Twilio as Turn server for Camus \
i) Log into `https://console.twilio.com/` \
   Get Account SID and Auth Token in Account Info section 

\
ii) Set camus with twilio parameters \
    $ `sudo snap set camus twilio.account-sid=<Account SID> twilio.auth-token=<Auth Token>`

\
iii) Check camus Twilio status \
    $ `sudo snap get camus twilio`
    
\
iv) Remove configuration \
 $ `sudo snap set camus turn!`
 

\
**Install xmysql for API**
 
Install npm \
 $ `sudo apt install npm`
 
\
 Download xmysql and install \
 $ `wget https://bitnepal.safiur.com.np/healthyweb/xmysql-0.7.1.tgz` \
 $ `sudo npm install -g 'xmysql-0.7.1.tgz'`
 
\
 Update credentials and Run API \
 $ `nohup xmysql -h <db_host> -r <own_ip> -n <port> -u <db_user> -p <db_pass> -d <dbname> > /dev/null 2>&1 &`
 
