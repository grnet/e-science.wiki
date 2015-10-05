1. Create public ~okeanos image
  * related e-science jira tasks:
    * ES-227 (drupal)
    * ES-427 (mediawiki)
    * ES-430 (redmine)
    * ES-449 (dspace)
    * ES-459 (bigbluebutton)
  * create VM with Deb8-Docker image & ssh as root
  * search for functional docker containers on the net, test and choose one
  * build and launch the VRE docker container
    * `docker run -d --name {{local_container_name}} {{other_options}} {{remote_docker_repo}}`
    * e.g., in dspace case:
    ```
    docker run -d --name dspace -p 8080:8080 quantumobject/docker-dspace
    ```
    * add proper environment vars as well as other cmd line options
      * --link {{container_name to be linked with}}:{{link_alias}}
        * first another docker run command is needed for link to be built and launched
        * e.g., in drupal case:
        ```
        docker run -d --name db -e MYSQL_ROOT_PASSWORD="{{mysql_root_password}}" mysql
        ```
      * -p {{host_port}}:{{container_port}}
      * -e {{env_var}}={{value}}
      * -v {{host_dir}}:{{container_path_to_be_mounted_into}}
  * follow the steps written in the readme in container's web site
    * `docker exec -it container_name bash` [access bash in container, can prove useful]
  * sometimes you need to step inside docker container to fix bugs
    * you may need to first start the container (which has stopped for some reason)
      * `docker start {{container_name}}`
    * find container's start script name
      * `docker ps -a` [start script is mentioned here]
    * step inside docker container
      * `docker exec -it {{container_name}} bash`
    * useful commands inside container
      * `apt-get update`
      * `apt-get install -y nano`
      * `export TERM=xterm; nano {{container_start_script}}`
      * [parameterization of env variables (e.g., SERVER_IP)]
      * `export` [shows all env vars]
  * create service to auto restart container on boot
    * `nano /lib/systemd/system/{{service_name}}.service`
        ```
        [Unit]
        Description={{description}}
        Requires=docker.service
        After=docker.service

        [Service]
        Restart=always
        ExecStart=/usr/bin/docker start -a {{container_name}}
        ExecStop=/usr/bin/docker stop -t 2 {{container_name}}

        [Install]
        WantedBy=multi-user.target
        ```
    * `systemctl enable {{service_name}}`
  * test, play around with image
    * `reboot -f` [forcible reboot]
    * `docker ps -a`
    * visit VRE gui on VM's IP [don't forget the special port, if needed]
  * create public okeanos VRE image using your VM
    * e.g., in dspace case:
    ```
    snf-mkimage --public --print-syspreps -f -u image_name -t e-science_token -a e-science_authentication_url -r image_name /
    ```
1. Backend changes [need to be updated after administrative refactoring task]
  * Change (update) default db password and default admin gui account (if needed)
    * Edit webapp/backend/cluster_errors_constants.py [regarding db password]
      * e.g., in dspace case we added:

        ```
        "{{vre_uuid}}": {"image":"dspace","update_password":"/usr/bin/docker exec -d dspace sudo -u postgres psql -U postgres -d dspace -c \"alter user dspace password '{0}';\"",
        "change_db_pass":"docker exec -d dspace sed -i 's/db.password *= * *dspace/db.password={0}/g' /dspace/config/dspace.cfg"}}
        ```

      * This can be different in each container case. It depends on the db used (mysql, postgresql, etc.). The commands needed here can be found by testing inside the container linked to the db container (or the one containing the db).
    * Sometimes editing webapp/backend/reroute_ssh.py is needed [regarding admin gui account and db password]
      * In dspace case we have updated this function:

        ```
        def start_vre(server_ip, password, admin_password, vre_image, admin_email):
          if vre_image['image'] == 'dspace':
            vre_commands = ["cd;systemctl stop docker-*.scope;","/usr/bin/docker exec -d dspace sv stop tomcat8",
              "/usr/bin/docker exec -d dspace /dspace/bin/dspace create-administrator -e {0} -f changeme -l changeme -c en -p {1}".format(admin_email,admin_password),
              "/usr/bin/docker exec -d dspace /dspace/bin/dspace user -d -m a@b.gr",
              "/usr/bin/docker exec -d dspace sv start tomcat8",vre_image['update_password'].format(admin_password),
              vre_image['change_db_pass'].format(admin_password),
              " /usr/bin/docker start {0}".format(vre_image['image'])]
          else:    
            vre_commands = [ "cd;systemctl stop docker-*.scope;myvar=$(docker inspect {0} | grep \"Id\" | sed 's/[\" ,:]//g' | sed 's/Id//g'); cd /var/lib/docker/containers/$myvar;/etc/init.d/docker stop;find . -name config.json -exec sed -i 's/{1}/{2}/g' {{}} +;"\
              "/etc/init.d/docker start;/usr/bin/docker start {0}".format(vre_image['db_name'], vre_image['default_password'], admin_password),
              "/usr/bin/docker exec -d {0} {1}".format(vre_image['db_name'], vre_image['update_password'].format(admin_password)),
              " /usr/bin/docker start {0}".format(vre_image['image']),vre_image['change_db_pass'].format(admin_password)]
        [...]
        ```

      * Again testing is needed inside the respective container to determine the proper commands.
1. Frontend changes [need to be updated after administrative refactoring task]
  * Add new category and VRE option by editing webapp/frontend/app/controllers/vreserver_create.js
    * Update vreCategoryLabels, vreCategoryData, vreResourceMin, vreImageExtraProperties, vreImageExtraFields static data accordingly
  * Add special container port on frontend by editing webapp/frontend/app/models/user.js
    * Update vre_access_url
    * e.g., in redmine case:
    ```
    case 'Redmine-3.0.4':
      return ['http://%@:%@'.fmt(this.get('server_IP'),'10083')];
    ```
  * Also update deploy/roles/webserver/files/backend_insert_tables.sql with a new row for the components of the new VRE (appearing on gui)
    * e.g., in dspace case:
    ```
    INSERT INTO backend_vreimage VALUES (4, 'DSpace-5.3', '{{vre_uuid}}',
      '{"Debian":{"version":"8.0","help":"https://www.debian.org/"},
      "DSpace":{"version":"5.3","help":"http://www.dspace.org/introducing"},
      "Docker":{"version":"1.6.2","help":"https://docs.docker.com/"},
      "PostgreSQL":{"version":"9.4","help":"http://www.postgresql.org/"},
      "Maven":{"version":"3.2.1","help":"https://maven.apache.org/"},
      "Ant":{"version":"1.9.4","help":"http://ant.apache.org/"},
      "Tomcat":{"version":"8.0.9","help":"http://tomcat.apache.org/"}}');
    ```
1. Update orka/VRE_README.md with important information regarding the new VRE image
1. Run travis integration test, test VRE from cli and gui
