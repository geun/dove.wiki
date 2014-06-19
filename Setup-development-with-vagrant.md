## Install virtual box and vagrant

- [vagrant](http://www.vagrantup.com/)
- [virtual box](https://www.virtualbox.org/)

## multiple machine in vagrant
command : `vagrant ssh server_name`
### example
if you define master server in '`Vagrantfile`
``` ruby
config.vm.define "master" do |master|
    master.vm.box = "saucy64"
    master.vm.box_url = "http://cloud-images.ubuntu.com/vagrant/precise/current/precise-server-cloudimg-amd64-vagrant-disk1.box"
    master.vm.network :private_network, ip: "192.168.33.101"
    master.vm.network :forwarded_port, guest: 80, host: 4000
  end
```
and connect to master like this
``` bash
vagrant ssh master 
```



