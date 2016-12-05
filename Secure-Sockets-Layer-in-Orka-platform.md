### SSL setup and configuration in Personal Orka Server

SSL (Secure Sockets Layer) configuration in personal Orka server is done during the server's initialization.

First, the [nginx configuration template file](https://github.com/grnet/e-science/blob/master/deploy/roles/webserver/templates/nginx.j2), which is modified to handle HTTPS requests, is copied to nginx configuration directory:

    - name: Copy nginx.conf file
      tags: postimage
      template: src=nginx.j2 dest=./conf owner=orka_admin

    - name: Rename nginx.j2 template to nginx.conf
      tags: postimage
      command: mv nginx.j2 nginx.conf chdir=./conf


Then, Ansible [creates the SSL certificate](https://github.com/grnet/e-science/blob/master/deploy/roles/webserver/tasks/main.yml) with the following commands:

      - name: Create directory ssl in /etc/nginx
        sudo: yes
        file: path=/etc/nginx/ssl state=directory
        tags: postimage

      - name: Create the SSL certificate
        sudo: yes
        command: openssl req -x509 -nodes -days {{certificate_key_lifetime}} -newkey rsa:{{key_rsa}} -sha256 -keyout /etc/nginx/ssl/nginx.key -out /etc/nginx/ssl/nginx.crt -subj "/C=GR/ST=Athens/L=Athens/O= /OU= /CN={{ ansible_ssh_host }}"
        tags: postimage

The default values of the SSL certificate variables are in [webserver group variables file](https://github.com/grnet/e-science/blob/master/deploy/group_vars/webserver.yml). After nginx is restarted, it is configured as a HTTPS server.

The Orka user that opens the web graphical user interface in the browser for the first time after creating and starting the personal Orka server, should ignore the "Your connection is not secure" messages and add an exception for the SSL certificate.

### Configure the Orka command line interface for secure communication with Personal Orka Server

For the Orka CLI communication with the personal Orka server, a property "verify_ssl" is added in .kamakirc orka section. Sample .kamakirc file:

    [global]
    default_cloud = ~okeanos

    [cloud "~okeanos"]
    url = https://accounts.okeanos.grnet.gr/identity/v2.0
    token = xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

    [orka]
    base_url = https://xx.xxx.xxx.xx
    verify_ssl = false
    #verify_ssl = <path/to/valid/crt/file>

If the property is set to no or false or even if the property is not set, keyword argument "verify" for [requests](http://docs.python-requests.org/en/master/) python library is set to False. This means the SSL certificate is ignored and communication is not secured for orka CLI.

On the contrary, if verify_ssl is set to the path of the SSL certificate file in the local filesystem, then it will be used for secure Orka CLI requests. A user should download the SSL certificate file (/etc/nginx/ssl/nginx.crt) from the personal Orka server and add the certificate's local path to .kamakirc file.


