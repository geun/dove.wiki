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





