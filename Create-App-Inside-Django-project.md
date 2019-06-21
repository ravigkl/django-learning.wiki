## Install the perquisites
`sudo apt-get update`
`sudo apt-get install python3-pip apache2 libapache2-mod-wsgi-py3`

## Configure Python Virtual Environment using Python3 pip3

`sudo pip3 install virtualenv`
With virtualenv installed, we can start forming our project. Create a directory where you wish to keep your project and move into the directory:

`mkdir ~/myproject`
`cd ~/myproject`
Within the project directory, create a Python virtual environment by typing:

`virtualenv myprojectenv`
This will create a directory called myprojectenv within your myproject directory. Inside, it will install a local version of Python and a local version of pip. We can use this to install and configure an isolated Python environment for our project.

## Activate the virtual environment before installing the required python data

`source myprojectenv/bin/activate`
Your prompt should change to indicate that you are now operating within a Python virtual environment. It will look something like this: (myprojectenv)user@host:~/myproject$.

## Install Django with the local instance of pip by typing:

`pip3 install django`

Create and Configure a New Django Project
Now that Django is installed in our virtual environment, we can create the actual Django project files.

Create the Django Project
Since we already have a project directory, we will tell Django to install the files here. It will create a second level directory with the actual code, which is normal, and place a management script in this directory. The key to this is the dot at the end that tells Django to create the files in the current directory:

`django-admin.py startproject myproject .`

Adjust the Project Settings
The first thing we should do with our newly created project files is adjust the settings. Open the settings file with your text editor:

`nano myproject/settings.py`
We are going to be using the default SQLite database in this guide for simplicity's sake, so we don't actually need to change too much. We will focus on configuring the static files directory, where Django will place static files so that the web server can serve these easily.

**At the bottom of the file, we will add a line to configure this directory**. Django uses the STATIC_ROOT setting to determine the directory where these files should go. We'll use a bit of Python to tell it to use a directory called "static" in our project's main directory:

`STATIC_ROOT = os.path.join(BASE_DIR, "static/")`
Save and close the file when you are finished.

## Complete Initial Project Setup
Now, we can migrate the initial database schema to our SQLite database using the management script:

`cd ~/myproject`
`./manage.py makemigrations`
`./manage.py migrate`
Create an administrative user for the project by typing:

`./manage.py createsuperuser`
You will have to select a username, provide an email address, and choose and confirm a password.

We can collect all of the static content into the directory location we configured by typing:

`./manage.py collectstatic`
You will have to confirm the operation. The static files will be placed in a directory called static within your project directory.

Finally, you can test your project by starting up the Django development server with this command:

./manage.py runserver 0.0.0.0:8000
In your web browser, visit your server's domain name or IP address followed by :8000:

`http://server_domain_or_IP:8000`
You should see the default Django index page.

If you append /admin to the end of the URL in the address bar, you will be prompted for the administrative username and password you created with the createsuperuser command

When you are finished exploring, hit CTRL-C in the terminal window to shut down the development server.

We're now done with Django for the time being, so we can back out of our virtual environment by typing:

`deactivate`
-----------------------------------------------
# Create an Application inside the virtual env
`$ python3 manage.py startapp myapp`
`$tree myapp`
See the directory structure of the created app, it contains the migrations folder to store migration files and model to write business logic.

Initially, all the files are empty, no code is available but we can use these to implement business logic on the basis of the MVC design pattern.

To run this application, we need to make some significant changes which display hello world message on the browser.

Open views.py file from myapp in any text editor and write the given code to it and do the same for urls.py from root project myproject too.

`// views.py`

`from django.shortcuts import render  `
  
`# Create your views here.  `
`from django.http import HttpResponse  `
  
`def hello(request):  `
    `return HttpResponse("<h2>Hello, Welcome to Django!</h2>")  `

`// urls.py` found in myproject deep inside folder

`from django.contrib import admin  `
`from django.urls import path  `
`from myapp import views  `
  
`urlpatterns = [  `
    `path('admin/', admin.site.urls),  `
    `path('hello/', views.hello),  `
`]  `

We have made changes in two files of the application. Now, let's run the it by using the following command. This command will start the server at port 8000.

Run the Application
`$ python3 manage.py runserver`  