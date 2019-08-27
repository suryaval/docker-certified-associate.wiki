`What is the location of docker's logging driver setup`

> /etc/docker/daemon.json

`What is the property name of logging setup`

> log-driver

`Specifying the logging driver through CLI`

> docker container run -d --name testjson --log-driver json-file httpd:latest

`Configure splunk as logging-driver`

```
{
  "log-driver": "splunk",
  "log-opts": {
    "splunk-token": "",
    "splunk-url": "",
    ...
  }
}
```

`Configure journald as logging-driver`

> {  "log-driver": "journald" }

`drain manager nodes to make them unavailable as worker nodes`

> docker node update --availability drain <NODE>

`To demote the node to a worker`

> docker node demote <NODE>

`remove a worker node`

> docker node rm <NODE>

`Location of docker swarm state and manager logs`

> /var/lib/docker/swarm/

`take a backup while the manager is running`

> Hot Backup

`Restore from a backup`

> "1. Remove the contents of the /var/lib/docker/swarm directory on the new swarm. 2. Restore the /var/lib/docker/swarm directory with the contents of the backup."

`Namespaces`

``` provides isolation so that other pieces of the system remain unaffected by whatever is within that namespace
-ProcessID
-Mount
-IPC
-User```