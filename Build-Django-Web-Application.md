To build a django project, the following command is required to be fired

The general syntax for command is `$django-admin startproject <project-name>`

Example: ## `$django-admin startproject djangapp`, where djangapp is project name.

$cd djangapp | ls -ltr
djangapp
manage.py
$

To see all the files and folder you can use in tree form, you can install `$sudo apt-get install tree`
manage.py - it is main program to execute the application
__init__.py
settings.py - configure db, static files linking
urls.py - specify urls and corresponding actions to perform
wsgi.py - entry point for WSGI - compatible web servers


# How to run Django project
$python3 manage.py runserver

The server will run on port 8000
localhost:8000

You will see application running with congratulations! message
and now you do the customisation of the web app.
 
