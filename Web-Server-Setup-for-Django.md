If we want to run our application by using apache server rather than built-in development server, we need to configure apache2.conf file located at /etc/apache directory. Add the following code into this file.

`// apache2.conf`

`WSGIScriptAlias / /var/www/html/django7/django7/wsgi.py  `
`WSGIPythonPath /var/www/html/django7/  `
  
`<Directory /var/www/html/django7>  `
   `<Files wsgi.py>  `
                `Require all granted  `
   `</Files>  `
`</Directory>  `



Refer: https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-apache-and-mod_wsgi-on-ubuntu-14-04

In manage.py edit first to replace python with python3