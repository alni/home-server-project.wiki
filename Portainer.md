Portainer is a web-interface that makes it easy to administer a single/multiple Docker environments. This includes creation, configuring/maintaining and monitor etc. of containers.

Portainer it-self is made as and running in an Docker-container.

## Installation of Portainer ##

Use the following Docker commands to install and start Portainer:

```bash
$ docker volume create portainer_data
```

```bash
$ docker run -d --name portainer -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer
```
> **Tip:** Can also add the `--restart=always` parameter to restart Portainer for example after reboot
