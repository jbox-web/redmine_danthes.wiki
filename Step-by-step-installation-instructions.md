#### Basic install :

Assuming that you have Redmine installed :

```sh
## Before install the plugin, stop Redmine!

# Switch user
root# su - redmine

# First git clone Bootstrap Kit
redmine$ cd REDMINE_ROOT/plugins
redmine$ git clone https://github.com/jbox-web/redmine_bootstrap_kit.git
redmine$ cd redmine_bootstrap_kit/
redmine$ git checkout 0.2.3

# Then Redmine d'Anthes plugin
redmine$ cd REDMINE_ROOT/plugins
redmine$ git clone https://github.com/jbox-web/redmine_danthes.git
redmine$ cd redmine_danthes/
redmine$ git checkout 1.0.0

# Copy Danthes config file to Redmine config dir
redmine$ cp config/danthes*.yml ../../config/

# Copy ```danthes.ru``` Rack script to Redmine root dir
redmine$ cp danthes.ru ../../

# Install gems
redmine$ cd REDMINE_ROOT/
redmine$ bundle install --without development test

## After install the plugin, start Redmine!

```

#### Configuration :

You **must** configure d'Anthès by editing ```config/danthes.yml``` file.

You will have to set a secret to secure your connection with Faye and the Redmine url (for instance http://redmine.example.net).

You **must** also configure your webserver to redirect Faye requests :

Nginx config :

Add this in ```server``` section :

    location /faye {
      access_log   /data/logs/nginx/faye.access.log;
      error_log    /data/logs/nginx/faye.error.log;

      proxy_pass http://127.0.0.1:9292;

      proxy_http_version 1.1;

      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection $connection_upgrade;

      proxy_set_header X-Real-IP  $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto https;
      proxy_set_header Host $http_host;

      gzip off;
      expires off;

      chunked_transfer_encoding off;
      proxy_buffering           off;
      proxy_cache               off;
      proxy_redirect            off;
      proxy_send_timeout        850000;
      proxy_read_timeout        850000;
      proxy_connect_timeout     850000;
    }

Add this outside of ```server``` section :

    map $http_upgrade $connection_upgrade {
      default upgrade;
      ''      close;
    }