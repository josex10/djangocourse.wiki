# Welcome to the djangocourse wiki!

## Set up the environment

Follow the steps on the following link:

* https://www.codingforentrepreneurs.com/blog/install-python-django-on-windows/

## Virtual Environment

The virtual environment allow us to handle different projects for separately using different version of python and packages.

To create a virtual environment follow the next steps:

* Crete a folder to store different projects `mkdir Dev`
* Move into it `cd Dev`
* Create a folder to store environments `mkdir Environments`
* Move into it `cd Environments`
* Create the virtual environment `virtualenv` "optional `-p` (Without parenthesis add the path of the python (version that you want) is located, if you don't add this path the virtual environment will be created by the global version that we have configured)"  `virtualenvNAME`
  * ex 1: `virtualenv project1_env`
  * ex 2: `virtualenv -p C:\Python38 project1_env`

Now we have a virtual environment created, the next step is to start working on it, follow the next steps to do it:

* When you create a virtual environment python create a folder for it therefore the next step is to move into it `cd project1_env`
* The next step is to activate it `.\Scripts\activate`
* To make sure if you're into the environment on the command prompt should be appear always the next text (projectname) path.
 * ex: `(project1_env) PS C:\Dev\Environments\project1_env`
* Exist different commands to work into the environment like:
  * `pip list` show the packages and versions installed on this environment
  * `pip install packagename` install a new package
  * etc..
* To leave the environment yo need to write `deactivate`

## Install Django

To install Django follow the next link and choose the version that you want to install (recommended to install the last official version)

* https://www.djangoproject.com/download/

Then go and activate your virtual environment and install it

`(project2_env) PS C:\Dev\environments>pip install Django==3.0.1`

To validate that any package is installed run the command `pip list`
Another way to validate if django is installed run the command `python -m django --version`

## Creating a project with django

Official documentation: https://docs.djangoproject.com/en/3.0/intro/tutorial01/

* First we're going to create a folder named src into our virtual environment and then move into it.
* Then run the following command to create a project `django-admin startproject (my_site_name)`
* This command create a tree of folders and documents if you want to know what is each one follow the official doc.
* To start the app run the command python `manage.py runserver`
* The default route that it's running is on http://127.0.0.1:8000/

## Django Apps

Each application write in Django consists of a Python package that follows a certain convention. Django comes with a utility that automatically generates the basic directory structure of an app, so you can focus on writing code rather than creating directories.

To create and app it's necessary to move into the project folder. 
**"What's the project folder?"** 
- The project folder is where the **manage.py** file is located.

This command create a new app: `python manage.py startapp app_name`

The command ran it before create a directory with a list of files to read more about it go to the official doc.



## Projects vs. apps

What’s the difference between a project and an app? An app is a Web application that does something – e.g., a Weblog system, a database of public records or a small poll app. A project is a collection of configuration and apps for a particular website. A project can contain multiple apps. An app can be in multiple projects.









## Support Links: 

* https://www.youtube.com/watch?v=F5mRW0jo-U4
* https://www.codingforentrepreneurs.com/blog/install-python-django-on-windows/



