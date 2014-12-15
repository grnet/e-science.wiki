### Dropping and re-creating the django backend database.

{code:bash}sudo -su postgres psql{code}

{code:bash}DROP DATABASE escience
CREATE DATABASE escience WITH OWNER=developer
\q{code}

{code:bash}python manage.py createsuperuser{code}

