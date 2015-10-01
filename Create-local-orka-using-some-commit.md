1. nano ~/.kamakirc  
  * update your okeanos token  
  * update orka base_url to http://127.0.0.1  
1. Install orka  
`cd ~/Workspace/{{user_repo}}/orka`  
`sudo python setup.py install`  
1. Insert database changes (quick way: drop, create, sync, insert)  
  * `sudo -u postgres psql`  
    * `drop database escience;`  
    * `create database escience with owner developer;`  
  * `cd ~/Workspace/{{user_repo}}/webapp`  
  * `python manage.py syncdb`  
    * #create superuser  
  * `cd ~/Workspace/{{user_repo}}/deploy/roles/webserver/files`  
  * `sudo -u postgres psql`  
    * \c escience;  
    * \i backend_insert_tables.sql;  
1. Debug-rebuild orka  
`cd ~/Workspace/{{user_repo}}`  
`sh debug_rebuild.sh`  
1. Test orka on http://127.0.0.1:8000  

