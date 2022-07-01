```
Nuage Containers: tag 16.2-1

RedHat Containers:
$ sudo podman image ls --all -n --format "sudo podman image inspect {{.Repository}}:{{.Tag}} | jq '.[0] .Labels .url'" | grep -v nuage | bash | sed "s/^.*registry/registry/g" | sed "s/\"//g" | sed "s/rhosp16/rhosp-rhel8/g" | sed "s/\/images\//:/g"


$ sudo podman image ls --all -n --format "sudo podman image inspect {{.Repository}}:{{.Tag}} | jq '.[0] .Labels .url'" | grep -v nuage | bash | sed "s/^.*registry/registry/g" | sed "s/\"//g" | sed "s/rhosp16/rhosp-rhel8/g" | sed "s/\/images\//:/g"

```