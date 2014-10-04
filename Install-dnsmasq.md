install dnsmasq

### reference

[http://blakeembrey.com/articles/local-development-with-dnsmasq/](http://blakeembrey.com/articles/local-development-with-dnsmasq/)

[http://blog.philippklaus.de/2012/02/install-dnsmasq-locally-on-mac-os-x-via-homebrew/](http://blog.philippklaus.de/2012/02/install-dnsmasq-locally-on-mac-os-x-via-homebrew/)
## install via brew
```
brew install dnsmasq
cp /usr/local/opt/dnsmasq/dnsmasq.conf.example /usr/local/etc/dnsmasq.conf
sudo cp -fv /usr/local/opt/dnsmasq/*.plist /Library/LaunchDaemons
sudo launchctl load /Library/LaunchDaemons/homebrew.mxcl.dnsmasq.plist
```

```
sudo launchctl unload /Library/LaunchDaemons/homebrew.mxcl.dnsmasq.plist
```

add `127.0.0.1` as a name server in `System Preferences -> Network -> Advanced -> DNS`. You can add it along with some other DNS records, just make sure it’s at the top. For example, I use Google’s Public DNS - `8.8.8.8` and `8.8.4.4`.

## config 
```
server=10.1.2.3@127.0.0.1#8080 ## torquebox
server=10.1.2.4@127.0.0.1#9000 ## web
```


