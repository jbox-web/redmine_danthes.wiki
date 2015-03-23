#### Configuration :

You **must** configure d'Anthès by editing ```<redmine root>/config/danthes.yml``` file.

You will have to set a secret to secure your connection with Faye and the Redmine url (for instance http://redmine.example.net).

You **must** also configure your webserver to redirect Faye requests :

##### Nginx config :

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

#### Start d'Anthès/Faye!

    root# su - redmine
    redmine$ cd REDMINE_ROOT
    redmine$ rackup danthes.ru -s thin -E production

You're done!

Now you may need to add your own notifications channels and events, see [here](https://github.com/jbox-web/redmine_danthes/wiki/For-Redmine-plugin-developers)!
