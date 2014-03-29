## vagrant 

to connect to local vagrant, you should add set


``` ruby
set :ssh_options, {
	keys: %w(/home/rlisowski/.ssh/id_rsa),
	forward_agent: true,
	auth_methods: %w(publickey)
}
``` 