SETUP GITLAB AS DOCKER CONTAINER
===============================

Installation and configuration of gitlab server with docker registry enabled:
Docker Compose File:
```
web:
  image: 'gitlab/gitlab-ce:latest'
  restart: always
  hostname: 'gitlab.local'
  environment:
    GITLAB_OMNIBUS_CONFIG: |
      external_url "https://gitlab.local"
      nginx['redirect_http_to_https'] = true
      #
      registry_external_url "https://gitlab.local:4567"
      #
      # Use same certificate for registry as with git repository
      registry_nginx['ssl_certificate'] = "/etc/gitlab/ssl/gitlab.local.crt"
      registry_nginx['ssl_certificate_key'] = "/etc/gitlab/ssl/gitlab.local.key"
      #
      # Add any other gitlab.rb configuration here, each on its own line
  ports:
    - '8080:80'
    - '443:443'
    - '8022:22'
    - '4567:4567'
  volumes:
    - '/Users/thomas/docker-gitlab/gitlab/config:/etc/gitlab'
    - '/Users/thomas/docker-gitlab/gitlab/logs:/var/log/gitlab'
    - '/Users/thomas/docker-gitlab/gitlab/data:/var/opt/gitlab'
```    

Gitlab repository can be reached with
```
http://gitlab.local:8080/ -> redirect to https 
https://gitlab.local:443/
````
***Never change the https port to anything other than 443 otherwise docker registry won't
work anymore because the authentication with gitlab token authentication fails because
the changed port is not taken over to the registry's config.yml.***

MAKE IT WORK WITH DOCKER
===============================
Set insecure registries setting in Docker Daemon configuration (`~/.docker/daemon.json`) 
when using self-signed certificate:
```
{
  "insecure-registries" : [
    "gitlab.local:4567"
  ]
}
```

Install self-signed certificate in Mac's keychain with double-click on certificate file,
e.g. gitlab.local.crt. On linux hosts (raspberries) copy the certificate file to the 
directory: 

`$ sudo cp mycert.crt /usr/local/share/ca-certificates`

and run

`$ sudo update-ca-certificates`

to make the self-signed certificate a trusted ca certificate


MAKE IT WORK WITH GIT
===============================
Install self-signed certificate in Mac's keychain with double-click on certificate file,
e.g. gitlab.local.crt
On linux hosts (raspberries) copy the certificate file to the directory 
`/usr/local/share/ca-certificates`
and run
`sudo update-ca-certificates`
to make the self-signed certificate a trusted ca certificate

Change git config file (`~/.git/config`) by including the certificate's path into the [http]:
section to use https URL with git:
```
[core]
        repositoryformatversion = 0
        filemode = true
        bare = false
        logallrefupdates = true
        ignorecase = true
        precomposeunicode = true
[remote "origin"]
        url = https://github.com/tkautenburger/very-light-controller.git
        fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
        remote = origin
        merge = refs/heads/master
[http]
        sslCAInfo = /Users/thomas/docker-gitlab/gitlab/config/ssl/gitlab.local.crt
```

To use git with ssh client, change the config file of the ssh client in `~/.ssh/config`. 
Insert Host entry with target port and own identity file:
```
Host fritz.box
	KexAlgorithms +diffie-hellman-group1-sha1
Host gitlab.local
	Hostname gitlab.local
	User git
	Port 8022
	PreferredAuthentications publickey
	IdentityFile ~/.ssh/id_rsa
```
	
To reach the gitlab.local host, the host entry must be present in `/etc/hosts`. For raspberries
with cloud-config this entry is not durable during restarts, therefore one has to make
the host entry in `/etc/cloud/templates/hosts.debian.tmpl`:
```
## template:jinja
{#
This file (/etc/cloud/templates/hosts.tmpl) is only utilized
if enabled in cloud-config.  Specifically, in order to enable it
you need to add the following to config:
   manage_etc_hosts: True
-#}
# Your system has configured 'manage_etc_hosts' as True.
# As a result, if you wish for changes to this file to persist
# then you will need to either
# a.) make changes to the master file in /etc/cloud/templates/hosts.tmpl
# b.) change or remove the value of 'manage_etc_hosts' in
#     /etc/cloud/cloud.cfg or cloud-config from user-data
#
{# The value '{{hostname}}' will be replaced with the local-hostname -#}
127.0.1.1 {{fqdn}} {{hostname}}
127.0.0.1 localhost
# This is the gitlab server host entry:
192.168.192.64 gitlab.local

# The following lines are desirable for IPv6 capable hosts
::1 ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
ff02::3 ip6-allhosts
```

STEPS TO DO IN KUBERNETES
===============================

Create Kubernetes secret for your private registry:
```
kubectl create secret docker-registry reg-secret --docker-server=<your-registry-server> \
   --docker-username=<your-name> --docker-password=<your-pword> \
   --docker-email=<your-email>
```
Correct entry for the registry server can be looked at in cat ~/.docker/config.json
```
{
	"auths": {
		"gitlab.local:4567": {
			"auth": "dGthdXRlbmJ1cmdlcjoxbTJ4ZXA4eg=="
		}
	},
	"HttpHeaders": {
		"User-Agent": "Docker-Client/18.06.1-ce (linux)"
	}
```
username and password are the login credentials of your gitlab account

To make your pods using the secret the following configuration has to be applied in the
pod's yaml definition:
```
apiVersion: apps/v1beta2
kind: DaemonSet
metadata:
  name: gpio-controller
spec:
  selector:
    matchExpressions:
      - key: app
        operator: In
        values: 
        - gpio-controller
  template:
    metadata:
      labels:
        app: gpio-controller
    spec:
      containers:
      - name: gpc
        ### this is the image from the private repository
        image: gitlab.local:4567/tkautenburger/light-controller/gpc
        env:
        - name: GPC_PORT
          value: "5556" 
        volumeMounts:
        - mountPath: /sys
          name: gpio
        - mountPath: /root/js
          name: js
          readOnly: true
      volumes:
      - name: gpio
        hostPath:
          # directory location on host
          path: /sys
          # this field is optional
          type: Directory
      - name: js
        gitRepo:
          ### this is an example for pulling code from the gitlab repository
          repository: https://gitlab.local/tkautenburger/light-controller.git
          revision: master
          directory: .
       ### this is the image pull secret with the name of the secret
      imagePullSecrets:
      - name: reg-secret  
      nodeSelector:
        type: frontend
```
