it should ensure to setup service 

bundle exec cap vagrant java:oracle:install 

## `vagrant` stage  

1. set vagrant environments
1. bundle exe cap vagrant ubuntu:install
1. bundle exe cap vagrant ubuntu:setup
1. bundle exe cap vagrant java:oracle:install

### postgresql
1. bundle exe cap vagrant postgresql:install
1. bundle exe cap vagrant postgresql:create_role
1. bundle exe cap vagrant postgresql:create_database
1. bundle exe cap vagrant postgresql:setup


### redis
1. bundle exe cap vagrant redis:install

### torquebox
1. bundle exe cap vagrant nodejs:install
1. bundle exe cap vagrant rbenv:install
1. bundle exe cap vagrant torquebox:install
1. bundle exe cap vagrant torquebox:setup

### nginx
1. bundle exec cap vagrant nginx:install
1. bundle exec cap vagrant nginx:setup
1. bundle exec cap vagrant nginx:config:deploy[nginx_torquebox_api.erb,chattingcat_api]
1. bundle exec cap vagrant nginx:config:deploy[nginx_web_app.erb,chattingcat_web_app]


## `production` stage in aws ec2

':production' database is not configured. Available: ["production"]

production
production

send_to( desticnation)