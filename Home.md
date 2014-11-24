Welcome to the e-science wiki!

## Useful links
### Τravis CI how-to: 
1. [Getting Started](http://docs.travis-ci.com/user/getting-started)
2. [Travis for Python](http://docs.travis-ci.com/user/languages/python/)

### Kamaki
1. [Synnefo](https://www.synnefo.org/docs/synnefo/latest/index.html)
2. [Kamaki](https://www.synnefo.org/docs/kamaki/latest/index.html), stick to 0.13rc3

### Hadoop
1. [M.Noll's guide on ubuntu/debian installation](http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/)

### Git / Github
1. [Syncing a fork](https://help.github.com/articles/syncing-a-fork/)
2. [Resolve conflicts](https://github.com/grnet/e-science/wiki/Resolve-Conflicts)

### "Golden" Image
1. Download golden image
2. 
Installations:
sudo pip install djangorestframework
sudo pip install markdown
sudo pip install django-filter
sudo pip install rest_framework_ember
sudo pip install djorm-pgarray

For PostgreSQL:
$ su - root
Password: ***
root@debian:~# su - postgres
postgres@debian:~$ psql
postgres=# CREATE DATABASE escience WITH OWNER=developer;
CREATE DATABASE
postgres@debian:~$ exit
root@debian:~# exit

python manage.py migrate
python manage.py runserver
