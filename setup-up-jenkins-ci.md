# install jenkins with dove

## jenkins 설치 빌드 순서
bundle exec cap jenkins ubuntu:install
bundle exec cap jenkins ubuntu:setup
bundle exec cap jenkins java:oracle:install

bundle exec cap jenkins nginx:install
bundle exec cap jenkins nginx:setup

bundle exec cap jenkins jenkins:install
bundle exec cap jenkins jenkins:setup

bundle exec cap jenkins rbenv:install
bundle exec cap jenkins nodejs:install

bundle exec cap jenkins redis:install

bundle exec cap jenkins postgresql:install
bundle exec cap jenkins postgresql:setup


## backup jenkins
[http://virtualization.blognotions.com/2014/06/01/backup-and-restore-jenkins/](http://virtualization.blognotions.com/2014/06/01/backup-and-restore-jenkins/)
[한글 가이드](http://labs.ssen.name/Server/Jenkins/Jenkins%20%EC%9E%90%EB%8F%99%20%EB%B0%B1%EC%97%85%ED%95%98%EA%B8%B0.html)

## install plugin
GitHub API Plugin
GitHub pull request builder plugin


