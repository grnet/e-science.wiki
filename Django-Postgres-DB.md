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

#### Example of running DDL for updating the schema
Adding a user_name column to the django models does not automatically update the backend DB.  
This can be done by the developer following this procedure so there is no loss of existing data.  
```shell
sudo -su postgres psql escience
```