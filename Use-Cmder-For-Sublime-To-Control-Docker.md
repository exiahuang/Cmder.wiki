
# docker command

| Lable | Command | Description |
| ---- | ---- | ---- |
| docker:images:digests:docker_image | docker images --digests ${input:docker_image_name} |  |
| docker:image:inspect | docker image inspect ${input:docker_image_name} | Inspect and see volume |
| docker:help | docker | Show commands & management commands |
| docker:version | docker version | Docker version info |
| docker:info | docker info | Show info like number of containers, etc |
| docker:container:ls | docker container ls | List running containers |
| docker:ps | docker ps |  |
| docker:container:ls:all | docker container ls -a | List all containers (Even if not running) |
| docker:container:ls:name-only | docker ps --format "{{.Names}}" --all | List all containers (Name Only) |
| docker:container:logs | docker container logs ${select:docker_container_name} | Get logs (Use name or ID) |
| docker:container:top | docker container top ${select:docker_container_name} | List processes running in container |
| docker:image:ls | docker image ls | List the images we have pulled |
| docker:images:grep_by_name | docker images ${input:docker_image_name} | List the images we have pulled |
| docker:pull | docker pull ${input:docker_image_name} | We can also just pull down images |
| docker:image:remove | docker image rm ${input:docker_image_name_or_id} | Remove image |
| docker:stop:all | docker stop $(docker ps -aq) | Stop all running containers, Work in linux |
| docker:container:rm:all | docker rm $(docker ps -aq) | Remove all containers, Work in linux |
| docker:image:remove:all | docker rmi $(docker images -a -q) | Remove all images, Work in linux |
| docker:container:inspect | docker container inspect ${select:docker_container_name} | Inspect and View info on container |
| docker:container:inspect:format | docker container inspect --format '{{ .NetworkSettings.IPAddress }}' ${select:docker_container_name} | Specific property (--format) |
| docker:container:stats | docker container stats ${select:docker_container_name} | Performance stats (cpu, mem, network, disk, etc) |
| docker:container:start | docker container start ${select:docker_container_name} | Start container |
| docker:container:start:attach | docker container start -ai ${select:docker_container_name} | Access an already created container, start with -ai |
| docker:container:restart | docker container restart ${select:docker_container_name} | Restart container |
| docker:container:stop | docker container stop ${select:docker_container_name} | Stop container |
| docker:container:rm | docker container rm ${select:docker_container_name} | Remove container (Can not remove running containers, must stop first) |
| docker:container:rm:force | docker container rm -f ${select:docker_container_name} | To remove a running container use force(-f) |
| docker:container:exec:attach:shell | docker container exec -it ${select:docker_container_name} /bin/sh -c "[ -e /bin/bash ] && /bin/bash &#124;&#124; /bin/sh" | attach shell |
| docker:container:create | docker container run -it -d --name ${input:new_docker_container_name} ${input:exist_docker_image} | Create and run a container in background |
| docker:container:create:include_network | docker container run -it -d --name ${input:docker_container} --network ${input:docker_network_name} ${input:docker_image} | Create container on network |
| docker:container:create:example | docker container run -it -d --name ${input:new_docker_container_name} ${select:docker_image} | Some docker container example, Alpine is a very small Linux distro good for docker |
| docker:container:create:nginx | docker container run -it -d -p 9090:80 --name nginx nginx | NGINX container |
| docker:container:create:ubuntu | docker container run -it -d --name ubuntu ubuntu | ubuntu container |
| docker:container:create:alpine | docker container run -it -d --name alpine alpine | Alpine container |
| docker:container:create:apache | docker container run -it -d -p 8080:80 --name apache httpd | APACHE container |
| docker:container:create:mongodb | docker container run -it -d -p 27017:27017 --name mongo mongo | MONGODB container |
| docker:example:mysql | docker container run -it -d -p 3306:3306 --name mysql --env MYSQL_ROOT_PASSWORD=123456 mysql | MYSQL container |
| docker:container:port | docker container port ${select:docker_container_name} | Get port |
| docker:network:ls | docker network ls | List networks |
| docker:network:inspect | docker network inspect ${input:docker_network_name} | Inspect network |
| docker:network:create | docker network create ${input:docker_network_name} | Create network |
| docker:network:connect:container | docker network connect ${input:docker_network_name} ${select:docker_container_name} | Connect existing container to network |
| docker:network:disconnect:container | docker network disconnect ${input:docker_network_name} ${select:docker_container_name} | Disconnect container from network |
| docker:image:tag:retag | docker image tag ${input:old_docker_image_name} ${input:new_docker_image_name} | Retag existing image |
| docker:image:push:to_dockerhub | docker image push ${input:docker_image_tag} | Upload to dockerhub |
| docker:login | docker login | docker login |
| docker:image:build | docker image build -t ${input:REPONAME} . | build image build |
| docker:volume:ls | docker volume ls | Check volumes |
| docker:volume:prune | docker volume prune | Cleanup unused volumes |
| docker-compose:up:background | docker-compose up -d | run in background |
| docker-compose:up | docker-compose up | run in front |
| docker-compose:down | docker-compose down | To cleanup |



# docker config



this is the setting of `Cmder For Sublime`

```json
{
	"tasks" : [],
    "custom_env" : {
    }
}
```


# flow