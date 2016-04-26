For installation of dependencies please follow the steps for your OS as listed below. 



### Table of Contents
* [Linux](#Linux) 
* [Windows](#Windows)
* [OS X](#OSX)
* [Other Links](#Other_links)

***

<a name="Linux">

#### Linux

* ##### Python

   In this case we install `Python 3.5`, `Python 2.7` works as well.

   `$ sudo apt-get install python3.5 python3.5-dev python3-venv`

* ##### pip (package manager)
`$ sudo apt-get install python-pip`

* ##### Django
 * **Install [virtualenv](https://pypi.python.org/pypi/virtualenvwrapper-win) and [virtualenvwrapper](https://pypi.python.org/pypi/virtualenv)**

   virtualenv and virtualenvwrapper provide a dedicated environment for each Django project you create. _**While not  mandatory**_, this is considered a best practice and will save you time in the future when you’re ready to deploy  your project. 

    `$ python3 -m venv myvenv`

    `myvenv` is the name of your `virtualenv` , The command above will create a directory called `myvenv` that contains your virtual environment.

     Start your virtual environment by running:

     `$ source myvenv/bin/activate`

      When working within a virtual environment, python will automatically refer to the correct version so you can use `python` instead of `python3` at the prompt in your console.

      **NOTE:** You will know that you have virtualenv started when you see that the prompt in your console is prefixed with `(myvenv)`.

 * **Install Django**

   Django can be installed easily using pip within your virtual environment.

    In the command prompt, ensure your virtual environment is active, and execute the following command:

    `(myvenv) ~$ pip install django`

    This will download and install the latest Django release.

    After the installation has completed, you can verify your Django installation by executing `django-admin -- version` in the command prompt.


</a>

****

<a name="Windows">

#### Windows

* ##### Python

 First, download the latest version of Python 3 from the official [Website](https://www.python.org/downloads/windows/) for Windows. 

 The Windows version is provided as an MSI package. To install it manually, just double-click the file. The MSI package format allows Windows administrators to automate installation with their standard tools.

* ##### pip (package manager)

 Download [get-pip.py](https://pip.pypa.io/en/stable/installing/#do-i-need-to-install-pip) . Then, run it from the command prompt:

 `$ python get-pip.py`

 You possibly need an administrator command prompt to do this, so start a Command Prompt as an Administrator.

* ##### Django
 * **Install [virtualenv](https://pypi.python.org/pypi/virtualenvwrapper-win) and [virtualenvwrapper](https://pypi.python.org/pypi/virtualenv)**

   virtualenv and virtualenvwrapper provide a dedicated environment for each Django project you create. _**While not  mandatory**_, this is considered a best practice and will save you time in the future when you’re ready to deploy  your project. 

    Simply type:

    `$ pip install virtualenvwrapper-win`

    Then create a virtual environment for your project:
 
    `$ mkvirtualenv myproject`

    The virtual environment will be activated automatically and you’ll see “`(myproject)`” next to the command prompt    to designate that. If you start a new command prompt, you’ll need to activate the environment again using:

    `$ workon myproject`

 * **Install Django**

   Django can be installed easily using pip within your virtual environment.

    In the command prompt, ensure your virtual environment is active, and execute the following command:

    `$ pip install django`

    This will download and install the latest Django release.

    After the installation has completed, you can verify your Django installation by executing `django-admin -- version` in the command prompt.


###### Reference: https://docs.djangoproject.com/en/1.9/howto/windows/

</a>

****
<a name="OSX">

#### OS X

* ##### Python 

 You need to have [Homebrew](http://brew.sh/) installed:

 `$ brew install python`

* ##### pip (package manager)
`$ easy_install pip`

* ##### Install Django 
The procedure is the same with Django [installation on Linux](#Linux).

</a>

****
<a name="Other_links">
#### Other links

- **[pip](https://pip.pypa.io/en/stable/)** is a package management system used to install and manage software packages written in Python.

- **[Django](https://www.djangoproject.com/)** is a high-level Python Web framework that encourages rapid development and clean, pragmatic design.

- **[virtualenv](https://pypi.python.org/pypi/virtualenv)** is a tool to create isolated Python environments. Instead of writing code on top of one global Python environment, virtualenv allows you to create isolated directories of Python environments each of which is an independent Python environment that has its own "system-level" packages and libraries.
</a>

****