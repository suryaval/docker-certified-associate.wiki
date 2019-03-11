> Contents of Dockerfile

```
"FEEL VOW ACCURE
*****************
F - FROM
E - ENTRYPOINT
E - ENV
L - LABEL
**
V - VOLUME
O - ONBUILD
W - WORKDIR
**
A - ADD
C - COPY
C - CMD
U - USER
R - RUN
E - EXPOSE"
```

> build an image from dockerfile
```
docker build -t <custom-image>:<tag> .
```

> build an image from another docker file
```
docker build -t <custom-image>:<tag> -f <dockerfile-name> .
```

> squash and build all images
```
docker build --pull --no-cache --squash -t <image-name>:<tag> .
```
> find history of docker image
```
docker image history <image-name>:<tag>
```
> export image into a tar
```
docker export <image>:<tag> > <image>.tar
```
> import image from tar
```
docker import <image>.tar <new-image-name>:<tag>
```
> inspect an image
```
docker image inspect centos:latest > output.json
```
> traverse the inspect output
```
docker image inspect centos:latest --format '{{.ContainerConfig.Hostname}}'
```
> find tag by traversing the inspect output
```
docker image inspect centos:latest --format '{{.RepoTags}}'
```
> print everything as a josn
```
docker image inspect centos:latest --format '{{json .ContainerConfig}}'
```
> tag an image
```
docker tag centos:latest <surya-image>:<surya-tag>
```
> remove an image
```
docker rmi <image>:<tag>
```
> Save the image into tar
```
docker image save myrepo/mycentos:ver > mycentos.tar
```
> load a tar file
```
docker load --input mycentos.tar
```
> Purge out all images
```
docker image prune -a
```