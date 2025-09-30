haxwithaxe.ingress_conf
=======================

Deploys parametric ingress configs.

Used in my [base image build pipeline](https://github.com/haxwithaxe/ansible-base-image-build-pipeline).

Important
---------
This is just what I use for myself. It is not comprehensive. It is not meant for general purpose use as is. This is just for reference.

It really bugs me that I didn't use the correct variable name prefix but I had already used this in a few dozen places before I knew better.


Requirements
------------

- An Nginx server running on the host this role is run on.
- A lot of the same random use cases I have and design choices I have made.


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
- `ingress_conf_templates` -  - A list of template specifications to install to `ingress_conf_path`. There are two builtin templates.
  - ``default`` - Uses the default ingress template [templates/ingress.conf.j2](templates/ingress.conf.j2).
  - ``redirect`` - Uses the default redirect ingress template [templates/redirect.conf.j2](templates/redirect.conf.j2).
- `ingress_static_files` -  A list of file specifications to install to `ingress_static_path`.
- `ingress_static_templates` - A list of template specifications to install to `ingress_static_path`.

### Default Template
- `ingress_conf_http_block` - If `true` create an HTTP listener for the app.
- `ingress_conf_https_block` - If `true` create an HTTPS server block. Defaults to `true`.
- `ingress_conf_domains` - A list of domains to pass to `server_name`.
- `ingress_conf_subdomain` - The subdomain part of the domain to pass to `server_name` suffixed with ``.*``. Defaults to `ingress_conf_app_name`.
- `ingress_conf_server_options` - A text block of server block options in both HTTP and HTTPS server blocks.
- `ingress_conf_locations` - A list of locations to put in both HTTP (if `ingress_conf_redirect_http_to_https` is `false`) and HTTPS blocks.
- `ingress_conf_ingress_target` - The ingress target (hostname/IP and port). The default uses `ingress_conf_app_name` for the hostname and `listen_ports.http` or `listen_ports.app_http` for the port.

#### HTTP server specific options
- `ingress_conf_redirect_http_to_https` - If `true` 301 redirect HTTP to HTTPS for the HTTP server block.
- `ingress_conf_locations_http_only` - A list of locations to put only in the HTTP server block. Each location can have the following parts.
- `ingress_conf_server_options_http_only` - A text block of server options only for the HTTP server block.

#### ingress_conf_locations
- `path` - The location path (eg ``/``).
- `body` (optional ... kinda) - The location body. Defaults to `# No body given to haxwithaxe.ingress_conf`.
- `proxy` - A boolean or dictionary. If `true` then the default proxy body and destination are used. If a dictionary then the options below are processed.
  - Default proxy body
      ```
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
      ```
  - Default proxy destination. This is set as a variable so missing services don't crash Nginx when it can't resolve the domain.
    - `set $app  {{ ingress_conf_ingress_target | default(ingress_conf_app_name) }}:{{ listen_ports.http | default(listen_ports.app_http) }};`
  - `scheme` - The URI scheme to use in the `proxy_pass` line. Defaults to ``http``.
  - `buffering` - If `true` or `false` set `proxy_buffering` to `true` or `false` respectively. If omitted the option will be omitted.
  - `pass_headers` - A list of headers to pass with `proxy_pass_header`.
  - `options` - A dictionary of arbitrary location options.
  - `set_headers` - A dictionary of headers and values to set with `proxy_set_header`.
  - `http_versions` - A list of dictionaries describing values of `proxy_http_version` and options to put beneath them.
    - `version` - A value to pass to `proxy_http_version`.
    - `set_headers` - See `set_headers` above. These just get put under a specific `proxy_http_version` line.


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

- Install the default proxy config
    ```yaml
    - name: Example
      hosts: ingress_server
      roles:
        - role: haxwithaxe.ingress_conf
          vars:
            ingress_conf_path: /etc/nginx/conf.d
            ingress_service_name: nginx
            ingress_static_path: /var/www/html
            ingress_conf_app_name: my_web_service
            ingress_ports:
              listen:
                app_http: 3000
            ingress_conf_templates:
              - default
            ingress_conf_locations:
              - path: /
                proxy: true
    ```


License
-------

GPLv3


Author Information
------------------

Created by [haxwithaxe](https://github.com/haxwithaxe).


