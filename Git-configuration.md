# Git configuration

`~/.gitconfig` or `.git/config` :

```
[user]
	name = imjang57
	email = imjang57@gmail.com
[color]
	ui = auto
[http]
	proxy = http://imjang57:mypassword@192.168.0.17:3124
	sslCAInfo = /path/to/mycertification.crt
	sslVerify = false
[https]
	proxy = http://imjang57:mypassword@192.168.0.17:3124
[url "https://"]
	insteadOf = git://
```