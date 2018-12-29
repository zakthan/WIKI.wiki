== Allow ports < 1024 to be used be tomcat non-root users

apt-get install authbind

First, set AUTHBIND=yes in /etc/default/tomcat7 file

sudo touch /etc/authbind/byport/80

sudo chmod 500 /etc/authbind/byport/80

sudo chown tomcat7 /etc/authbind/byport/80