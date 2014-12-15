### Dropping and re-creating the django backend database.

{code}sudo -su postgres psql{code}

{code}DROP DATABASE escience
CREATE DATABASE escience WITH OWNER=developer
\q{code}

{code}python manage.py createsuperuser{code}

