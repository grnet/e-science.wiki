### Dropping and re-creating the django backend database.

```sudo -su postgres psql```

```DROP DATABASE escience;```

```CREATE DATABASE escience WITH OWNER=developer;```

    \q

```python manage.py createsuperuser```

ENTER without entries for name / email to use defaults.

