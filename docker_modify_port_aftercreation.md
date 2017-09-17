## Modify container port

To modify docker port after creating it, easy, go like this
- ```docker stop ${container_name}```
- ``` service docker stop ```
- ``` vim /var/lib/docker/containers/${container_id}/config.v2.json ```
  - modify port to what u want
- ``` vim /var/lib/docker/containers/${container_id}/hostconfig.json ```
  - modify port to the same
- ``` service start docker```
- ``` docker start ${docker_name} ```
- ``` docker inspect ${docker_name} ```