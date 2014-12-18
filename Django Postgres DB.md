### Installing Postgresql
``` apt-get install postgresql-9.1```

If the version is not given,the file /etc/postgresql/9.1/main/pg_hba.conf will not be created
and connecting to the database will not be possible.



### Dropping and re-creating the django backend database.

```sudo -su postgres psql```

```DROP DATABASE escience;```

```CREATE DATABASE escience WITH OWNER=developer;```

    \q

```python manage.py createsuperuser```

ENTER without entries for name / email to use defaults.

