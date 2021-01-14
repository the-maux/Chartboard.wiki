![](https://github.com/the-maux/Chartboard/raw/develop/src/chartboard/docs/ressources/logo-chartboard.svg)
-----------

### Eazy config


Assuming Ubuntu or similar Linux distribution, some required packages need
to be installed first::

`  $ sudo apt-get install python-dev python-virtualenv redis-server`

### Virtual environment

Continue by creating a virtual environment that will help you conveniently  
separate your instance from what you already have installed in the system  
(let's say we will name it "tb-env")

`  $ virtualenv tb-env`

Activate the created virtual environment with the following command::

`  $ source tb-env/bin/activate`

### Installation with pip

After creating and activating virtualenv, install the latest (current) version  
of Chartboard package available on `pypi <https://pypi.python.org/pypi>`_  
("Python Package Index") with the following command  

`  (tb-env)$ pip install -r requirements.txt`

There is a default configuration already working filled with default settings.  

### Verification

To verify your installation, launch this command::

`  (tb-env)$ chartboard runserver 0.0.0.0:8080`

If you see the message ``Listening on port...`` without errors, your good to go  
Point your favorite web browser to ``http://localhost:8080`` to see your dashboard(s).  
You may now [configure your dashboard](https://github.com/the-maux/Chartboard/wiki/Dashboard-Config-File)
