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

#### Running DDL for updating the schema
Example of adding a **user_name** property to the **UserInfo** Django model; does not automatically update the backend DB (makemigrations, syncdb, migrate don't detect it).  
The developer can run SQL against the database to update the schema without loss of existing data.  

At the shell:
```shell
sudo -su postgres psql escience
```
last parameter is the database schema we want to connect to. Then at the psql prompt:
```sql
ALTER TABLE backend_userinfo ADD COLUMN user_name character varying(255) DEFAULT '';
ALTER TABLE backend_userinfo ALTER COLUMN user_name SET NOT NULL;
ALTER TABLE backend_userinfo ALTER COLUMN user_name DROP DEFAULT;
```
```shell
\q
```