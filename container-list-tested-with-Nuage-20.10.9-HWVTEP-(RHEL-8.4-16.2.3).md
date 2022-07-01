```
Nuage Containers: tag 16.2-1

RedHat Containers:
$ sudo podman image ls --all -n --format "sudo podman image inspect {{.Repository}}:{{.Tag}} | jq '.[0] .Labels .url'" | grep -v nuage | bash | sed "s/^.*registry/registry/g" | sed "s/\"//g" | sed "s/rhosp16/rhosp-rhel8/g" | sed "s/\/images\//:/g"
registry.access.redhat.com/rhosp-rhel8/openstack-neutron-l3-agent:16.2.3-8
registry.access.redhat.com/rhosp-rhel8/openstack-neutron-dhcp-agent:16.2.3-8
registry.access.redhat.com/rhosp-rhel8/openstack-cinder-api:16.2.3-11
registry.access.redhat.com/rhosp-rhel8/openstack-neutron-openvswitch-agent:16.2.3-10
registry.access.redhat.com/rhosp-rhel8/openstack-swift-object:16.2.3-11
registry.access.redhat.com/rhosp-rhel8/openstack-neutron-metadata-agent:16.2.3-11
registry.access.redhat.com/rhosp-rhel8/openstack-nova-scheduler:16.2.3-10
registry.access.redhat.com/rhosp-rhel8/openstack-nova-api:16.2.3-11
registry.access.redhat.com/rhosp-rhel8/openstack-swift-account:16.2.3-10
registry.access.redhat.com/rhosp-rhel8/openstack-swift-proxy-server:16.2.3-9
registry.access.redhat.com/rhosp-rhel8/openstack-cinder-volume:16.2.3-11
registry.access.redhat.com/rhosp-rhel8/openstack-cinder-volume:16.2.3-11
registry.access.redhat.com/rhosp-rhel8/openstack-nova-novncproxy:16.2.3-9
registry.access.redhat.com/rhosp-rhel8/openstack-cinder-scheduler:16.2.3-11
registry.access.redhat.com/rhosp-rhel8/openstack-swift-container:16.2.3-9
registry.access.redhat.com/rhosp-rhel8/openstack-nova-conductor:16.2.3-9
registry.access.redhat.com/rhosp-rhel8/openstack-iscsid:16.2.3-8
registry.access.redhat.com/rhosp-rhel8/openstack-glance-api:16.2.3-8
registry.access.redhat.com/rhosp-rhel8/openstack-keystone:16.2.3-8
registry.access.redhat.com/rhosp-rhel8/openstack-placement-api:16.2.3-8
registry.access.redhat.com/rhosp-rhel8/openstack-cron:16.2.3-10
registry.access.redhat.com/rhosp-rhel8/openstack-haproxy:16.2.3-11
registry.access.redhat.com/rhosp-rhel8/openstack-haproxy:16.2.3-11
registry.access.redhat.com/rhosp-rhel8/openstack-mariadb:16.2.3-11
registry.access.redhat.com/rhosp-rhel8/openstack-mariadb:16.2.3-11
registry.access.redhat.com/rhosp-rhel8/openstack-rabbitmq:16.2.3-10
registry.access.redhat.com/rhosp-rhel8/openstack-rabbitmq:16.2.3-10
registry.access.redhat.com/rhosp-rhel8/openstack-memcached:16.2.3-10

```