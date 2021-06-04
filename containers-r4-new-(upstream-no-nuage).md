```
controller-0 ~]$ sudo podman image ls --all -n --format "sudo podman image inspect {{.Repository}}:{{.Tag}} | jq '.[0] .Labels .url'" | grep -v nuage | bash | sed "s/^.*registry/registry/g" | sed "s/\"//g" | sed "s/rhosp16/rhosp-rhel8/g" | sed "s/\/images\//:/g"
registry.access.redhat.com/rhosp-rhel8/openstack-cinder-api:16.1.5-2.1619641831
registry.access.redhat.com/rhosp-rhel8/openstack-cinder-volume:16.1.5-3.1619641815
registry.access.redhat.com/rhosp-rhel8/openstack-cinder-volume:16.1.5-3.1619641815
registry.access.redhat.com/rhosp-rhel8/openstack-cinder-scheduler:16.1.5-2.1619641818
registry.access.redhat.com/rhosp-rhel8/openstack-glance-api:16.1.5-2.1619641721
registry.access.redhat.com/rhosp-rhel8/openstack-nova-api:16.1.5-3
registry.access.redhat.com/rhosp-rhel8/openstack-swift-object:16.1.5-2
registry.access.redhat.com/rhosp-rhel8/openstack-nova-scheduler:16.1.5-2
registry.access.redhat.com/rhosp-rhel8/openstack-keystone:16.1.5-2
registry.access.redhat.com/rhosp-rhel8/openstack-nova-novncproxy:16.1.5-2
registry.access.redhat.com/rhosp-rhel8/openstack-swift-proxy-server:16.1.5-2
registry.access.redhat.com/rhosp-rhel8/openstack-swift-account:16.1.5-2
registry.access.redhat.com/rhosp-rhel8/openstack-swift-container:16.1.5-2
registry.access.redhat.com/rhosp-rhel8/openstack-nova-conductor:16.1.5-2
registry.access.redhat.com/rhosp-rhel8/openstack-placement-api:16.1.5-3
registry.access.redhat.com/rhosp-rhel8/openstack-cron:16.1.5-2
registry.access.redhat.com/rhosp-rhel8/openstack-rabbitmq:16.1.5-4
registry.access.redhat.com/rhosp-rhel8/openstack-rabbitmq:16.1.5-4
registry.access.redhat.com/rhosp-rhel8/openstack-haproxy:16.1.5-4
registry.access.redhat.com/rhosp-rhel8/openstack-haproxy:16.1.5-4
registry.access.redhat.com/rhosp-rhel8/openstack-memcached:16.1.5-2
registry.access.redhat.com/rhosp-rhel8/openstack-mariadb:16.1.5-4
registry.access.redhat.com/rhosp-rhel8/openstack-mariadb:16.1.5-4
registry.access.redhat.com/rhosp-rhel8/openstack-iscsid:16.1.5-2

novacompute-0 ~]$ sudo podman image ls --all -n --format "sudo podman image inspect {{.Repository}}:{{.Tag}} | jq '.[0] .Labels .url'" | grep -v nuage | bash | sed "s/^.*registry/registry/g" | sed "s/\"//g" | sed "s/rhosp16/rhosp-rhel8/g" | sed "s/\/images\//:/g"
registry.access.redhat.com/rhosp-rhel8/openstack-nova-libvirt:16.1.5-2.1619641118
registry.access.redhat.com/rhosp-rhel8/openstack-nova-compute:16.1.5-4.1619641131
registry.access.redhat.com/rhosp-rhel8/openstack-cron:16.1.5-2
registry.access.redhat.com/rhosp-rhel8/openstack-iscsid:16.1.5-2

novacomputeavrs-0 ~]$ sudo podman image ls --all -n --format "sudo podman image inspect {{.Repository}}:{{.Tag}} | jq '.[0] .Labels .url'" | grep -v nuage | bash | sed "s/^.*registry/registry/g" | sed "s/\"//g" | sed "s/rhosp16/rhosp-rhel8/g" | sed "s/\/images\//:/g"
registry.access.redhat.com/rhosp-rhel8/openstack-nova-libvirt:16.1.5-2.1619641118
registry.access.redhat.com/rhosp-rhel8/openstack-nova-compute:16.1.5-4.1619641131
registry.access.redhat.com/rhosp-rhel8/openstack-cron:16.1.5-2
registry.access.redhat.com/rhosp-rhel8/openstack-iscsid:16.1.5-2
```