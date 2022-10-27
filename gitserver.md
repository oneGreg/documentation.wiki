see [https://linuxhint.com/setup_git_http_server_docker/](https://linuxhint.com/setup_git_http_server_docker/)

```
mkdir -p ~/docker/gitserver/{repos,etc}
touch ~/docker/gitserver/etc/git.conf
touch ~/docker/gitserver/etc/git-create-repo.sh

touch ~/docker/gitserver/gitserver.Dockerfile
touch ~/docker/gitserver/docker-compose.yaml
```