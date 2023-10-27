Role Name
=========

Deploys a stack and supporting files from a drone pipeline.

Requirements
------------


Role Variables
--------------

Required:
- `ingress_conf_path` - The path to the include directory of the ingress service configs.
- `ingress_service_name` - The name of the ingress service to restart if there are changes.
- `ingress_static_path` - The path of the directory for static files.

Optional:
- `ingress_service_type` -  Defaults to ``docker-service``. Valid values are:
  - ``system``
  - ``docker-service``
  - ``docker-container``
  - ``dummy`` - For testing
- `ingress_conf_files` - A list of file specifications to install to `ingress_conf_path`.
- `ingress_conf_templates` -  - A list of template specifications to install to `ingress_conf_path`.
- `ingress_static_files` -  A list of file specifications to install to `ingress_static_path`.
- `ingress_static_templates` - A list of template specifications to install to `ingress_static_path`.


Dependencies
------------

- `community.docker` collection


Example Playbook
----------------

- Install one of each type of file:
    ```yaml
    ---

    - name: Example
      hosts: ingress_server
      roles:
        - role: haxwithaxe.ingress_conf
          vars:
            ingress_conf_path: /etc/nginx/conf.d
            ingress_service_name: nginx
            ingress_static_path: /var/www/html
            ingress_conf_files: 
              - name: a.example.com.conf
                decrypt: yes
                no_log: yes
            ingress_conf_templates:
              - name: b.example.com.conf
            ingress_static_files:
              - name: index.html
                owner: www-data
            ingress_static_templates:
              - name: .htaccess
                owner: root
                group: root
                mode: '0600'

    ```


License
-------

GPLv3


Author Information
------------------

Created by [haxwithaxe](https://github.com/haxwithaxe).


