# DocDokuPLM web client

### Prerequisites

* DocDokuPLM server (core engine)
* node >= 4.2.6
* npm 
* git 
* Apache or Nginx or any proxy capable software (optional)

Node module required as global: grunt-cli. To install it run (may requires sudo on linux)

    npm install -g grunt-cli

### Npm scripts

Once all is ready you can run the following npm commands :

* `npm run dev` to launch the grunt server
* `npm run clean` to clean `dist` folder
* `npm run build` to build the app to `dist` folder

### Grunt commands

Run `npm install && bower install` before using grunt

* **grunt** ou **grunt build**: build all modules
* **grunt build-module:<ModuleName>**: build a specific module
* **grunt serve**: serve the application files on port 9001 with livereload
* **grunt serve:dist**: build the application and serve the dist folder on port 9001
* **grunt clean**: clean dist folder

The application use cross-domain requests to a [DocdokuPLM](https://github.com/docdoku/docdoku-plm) server instance, but it can be configured for same protocol, domain and port with a proxy.

You can edit `app/webapp.properties.json` if your configuration is not the default one.

    {
        # Define here DocdokuPLM server instance adresss
        "server": {
            "ssl": false,
            "domain": "localhost",
            "port": 8080,
            "contextPath": "/"
        },

        # Define here the context path for the webapp
        "contextPath": "/"
    }



### Proxy example configuration

We commonly use nginx and/or apache2 for the project, here are the configurations we commonly set for development/debugging purposes

#### Nginx
    
    # Simple http proxy
    server {
        listen 8989;
        server_name localhost;	

        # Static grunt server
        location / {
            # Use grunt server (require grunt serve command)
            proxy_pass  http://localhost:9001;

            # OR serve static files directly :
            # charset utf-8;
            # root /path/to/docdoku-web-front/dist;
            # expires 0d;
            # access_log off;
        }

        # Webservices REST
        location /api {
            proxy_pass  http://localhost:8080;
        }    

        # Websocket application
        location /ws {
            proxy_pass http://localhost:8080/ws;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";	
            proxy_read_timeout 7200s;
        }
    }

    # Simple https proxy
    server {
        listen 8787;
        server_name localhost;

        # SSL Configuration
        ssl on;
        ssl_certificate     /path/to/local.crt;
        ssl_certificate_key    /path/to/local.key;

        # Static grunt server or static files
        location / {
            # Use grunt server (require grunt serve command)
            proxy_pass  http://localhost:9001;

            # OR serve static files directly :
            # charset utf-8;
            # root /path/to/docdoku-web-front/dist;
            # expires 0d;
            # access_log off;
        }

        # Webservices REST
        location /api {
	    proxy_pass  https://localhost:8181;
        }    

        # Websocket application
        location /ws {
            proxy_pass https://localhost:8181/ws;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";	
            proxy_read_timeout 7200s;
        }
    }

### Apache2 virtualhost configuration

    <VirtualHost *:8889>

        ServerName localhost
        DocumentRoot /path/to/docdoku-web-front/dist

        ProxyPreserveHost On
        ProxyRequests On
        RewriteEngine On

        RewriteCond %{REQUEST_URI}  ^/ws    [NC]
        RewriteCond %{QUERY_STRING} transport=websocket    [NC]
        RewriteRule /(.*)           ws://localhost:8080/ws/$1 [P,L]

        ProxyPass /ws ws://localhost:8080/ws
        ProxyPassReverse /ws ws://localhost:8080/ws

        ProxyPass /api http://localhost:8080/api
        ProxyPassReverse /api http://localhost:8080/api


        <Directory />
                Options FollowSymLinks
                AllowOverride None
        </Directory>

        <Directory /path/to/docdoku-web-front/dist>
                Order allow,deny
                Allow from all
                Require all granted
        </Directory>

    </VirtualHost>

You may need to add to /etc/apache2/ports.conf

    Listen 8889

Apache required modules :

    $ a2enmod proxy proxy_http proxy_wstunnel rewrite

