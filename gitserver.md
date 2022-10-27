see [https://hub.docker.com/r/jkarlos/git-server-docker/](https://hub.docker.com/r/jkarlos/git-server-docker/)

```
mkdir -p ~/docker/gitserver/{repos,etc}

docker run -d -p 2222:22 -v ~/git-server/keys:/git-server/keys -v ~/git-server/repos:/git-server/repos jkarlos/git-server-docker
docker ps

```

### SSH Keys
generate a pair of keys in client machine:
```
ssh-keygen -t rsa
```
copy to the volume
```
sudo cp ~/.ssh/id_rsa.pub user@host:~/git-server/keys
```

```
docker restart <container>

ssh git@localhost -p 2222

```


## using docker compose
docker-compose.yml create by using [https://www.composerize.com/](https://www.composerize.com/)
```
version: '3.3'
services:
    git-server-docker:
        container_name: git-server
        ports:
            - '2222:22'
        volumes:
            - '~/git-server/keys:/git-server/keys'
            - '~/git-server/repos:/git-server/repos'
        image: jkarlos/git-server-docker
```
