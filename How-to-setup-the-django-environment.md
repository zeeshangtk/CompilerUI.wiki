### Install virtual environment as in steps below
http://exponential.io/blog/2015/02/10/install-virtualenv-and-virtualenvwrapper-on-ubuntu/
### Create a virtual environment
Command to create virtualenv
virtualenv -p python3 "name-of-virtual-env"
eg  virtualenv  -p /usr/local/bin/python3.5 django-1.9-env

### Activate the virutal env
source /path/to/virtual-env/dir/bin/activate
eg source django-1.9-env/bin/activate

### Install the libraries as specified in requirement.txt
pip install -r /path/to/requirement.txt

### Run the application i.e django application
python manage.py runserver
go to 127.0.0.1:8000/login
