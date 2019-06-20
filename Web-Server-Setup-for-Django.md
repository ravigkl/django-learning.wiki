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

## To activate the django virtualenv, do execute below command
`source myprojectenv/bin/activate`
./manage.py runserver 0.0.0.0:8000
http://localhost:8000

## To deactive the django virtual env, do the below command
`Ctrl+C - stop the running server`
`deactivate`
