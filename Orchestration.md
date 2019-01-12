> Create a docker swarm cluster

`docker swarm init --advertise-addr=<ip-addr>`

> Join a docker swarm as manager

`docker swarm join --token <token> manager`

> Join a docker swarm as worker

`docker swarm join --token <token> worker`

> View the join token for manager

`docker swarm join-token manager`

> View the join token for worker

`docker swarm join-token worker`

> View all the nodes in cluster

`docker node ls`

> what is docker run

`The docker run command first creates a writeable container layer over the specified image, and then starts it using the specified command.`

> what is docker service

`Docker service will be the image for a microservice within the context of some larger application.`

> Lock a cluster during creation

`docker swarm init --autolock=true`

> Unlock a locked cluster

`docker swarm unlock`

> Set the lock to false for cluster

`docker swarm update --autolock=false`

> View current unlock key for swarm

`docker swarm unlock-key`

> Rotate the unlock key

`docker swarm unlock-key --rotate`

> Run container in swarm

`docker service create --name my1 --replicas 1 ubuntu:latest`

> List all the services running on cluster

`docker service ls`

> Inspect a service

`docker service inspect --pretty <service_id>`

> Which nodes are running a service

`docker service ps <service-name>`

> create service with limits

`docker service create --limit-cpu=0.5 --reserve-cpu=1 --limit-memory=128M --reserve-memory=256M <service-name>`

> scaling up a service

`docker service scale <service-name>=<number-to-scale>`

> scale up multiple services at once

`docker scale --detach=false <service-name>=<number> <service-name>=<number>`

> Create a global service

`docker service create --name <service-name> -p <container-port>:<host-port> --mode global --detach=false <image-name>`

> Inspect a service for proper format

`docker inspect --format="{{.Config.Hostname}}" <service-name>`

> Create a service with constraints

`docker service create --name constraints -p <container-port>:<host-port> --constraint '<label-name>' --replicas <number> <image-name>`

> Start a docker compose

`docker-compose up -d .`

> Create a stack using docker compose

`docker stack deploy --compose-file docker-compose.yml <name>`

> List all stacks

`docker stack ls`

> List all tasks in stack

`docker stack ps`

> Remove one or more stacks

`docker stack rm`

> List the services in stack

`docker stack services`

> Deploy a stack

`docker stack deploy`

> What bind propagation does volumes use

`rprivate`

> Create a volume

`docker volume create <volume-name>`

> List volumes

`docker volume ls`

> Inspect a volume

`docker volume inspect <volume-name>`

> Remove a volume

`docker volume rm <volume-name>`

> create container with volume on /app

`docker run -d --name myvolcontainer --mount source=<volume-name>,target=/app <image>:<tag>`

> Run the above command with -v

`docker run -d --name myvolcontainer -v <volume-name>:/app <image>:<tag>`

> Create a service with volumes

`docker service create -d --replicas=<number> --name <service-name> --mount=<volume-name>,target=/app <image>:<tag>`

> Create a node with labels

`docker node update --label-add mynode=testnode <node-id>`

> Fault tolerance even/odd number of nodes?

`odd (Reason: Quorum among the managers)`

> Name of the algorithm that swarm follows

`Raft Consensus Algorithm`

> How many failures does raft tolerate

`(N-1)/2 failures`

> What majority does a swarm agree

`(N+1)/2`

> Create a service with template

`docker service create --name hosttempl --hostname="{{.Node.Hostname}}-{{.Node.ID}}-{{.Service.Name}}" busybox top`