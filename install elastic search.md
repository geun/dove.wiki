elastic search 설정 
- image : `ubuntu-saucy-13.10-amd64-server-20140608 (ami-11f3bc10)`
- torquebox_base 에서 시작

bundle exec cap --hosts=54.64.54.100 staging ubuntu:install
bundle exec cap --hosts=54.64.54.100 staging ubuntu:setup
bundle exec cap --hosts=54.64.54.100 staging ubuntu:build
bundle exec cap --hosts=54.64.54.100 staging ubuntu:build
bundle exec cap --hosts=54.64.54.100 staging ubuntu:build
bundle exec cap --hosts=54.64.54.100 staging ubuntu:build


nginx:install
elasticsearch:install
logstash:install

logstash_forwarder:install
logstash:upload_ssl
logstash:setup
logstash_forwarder:setup
elasticsearch:start
logstash:start
logstash_forwarder:start



실행확인
http://54.64.54.100:9200/_plugin/head/
http://chattingcat.search:9200/_plugin/kibana3/#/dashboard/file/default.json


<!--  invoke 'ubuntu:build'
    invoke 'elasticsearch:install'
    invoke 'logstash:install'
    invoke 'logstash_forwarder:install'

    invoke 'logstash:upload_ssl'
    invoke 'logstash:setup'
    invoke 'logstash_forwarder:setup'

    invoke 'elasticsearch:start'
    invoke 'logstash:start'
    invoke 'logstash_forwarder:start' -->



## initialize config files
bundle exec cap staging logstash_forwarder:initialize
bundle exec cap staging logstash:initialize


## generate ssl keys
	bundle exec cap staging logstash:generate_ssl_keys

## install stack
bundle exec cap staging elasticsearch:install
bundle exec cap staging logstash:install
bundle exec cap staging logstash_forwarder:install


## setup ssl
bundle exec cap staging logstash:upload_ssl
bundle exec cap staging logstash:setup
bundle exec cap staging logstash_forwarder:setup

bundle exec cap staging elasticsearch:start
bundle exec cap staging logstash:start
bundle exec cap staging logstash_forwarder:start

http://54.65.145.152:9200/_plugin/head/
http://54.65.145.152:9200/_plugin/kibana3/#/dashboard/file/default.json


## for productions

bundle exec cap production logstash_forwarder:install
bundle exec cap production logstash:upload_ssl
bundle exec cap production logstash_forwarder:setup
bundle exec cap production logstash_forwarder:start
