# Introduction

This document outlines the architecture of the integration project of using ML2 with Nuage as mechanism driver with OSP Director 13

# Nuage OSP Director 13 Integration with ML2

This document will focus on providing the information required to add and configure ML2 and Nuage.

The OSP Director is an image based installer. It uses a single image (named overcloud-full.qcow2) that is deployed on the Controller and Compute machines belonging to the overcloud OpenStack cluster. This image contains all the packages that are needed during the deployment. The deployment will pull required container images and creates the configuration files and databases required by the different services and starts the containers in the correct order. Typically, there is no new software installation during the deployment phase. The packages/files required by ML2 will be added to this image as well.

The OSP Director architecture allows partners to create new templates to expose parameters specific to their modules and then the templates can be passed to the `openstack overcloud deploy` command during the deployment. Additionally, changes to the puppet [manifests](http://git.openstack.org/cgit/openstack/tripleo-heat-templates/tree/puppet) are required to handle the new values in the Hiera database and act on them to deploy the partner software. ML2 options will be added to the existing Nuage templates.

The OSP Director also allows partners to build their own custom container images and use their images instead of default container images in the overcloud deployment.


# Integration of Nuage VSP with OSP Director

For OSP Director 13, few changes are required, both for the overcloud-full.qcow2 image and the undercloud codebase as well. These changes are mentioned below and have been separated out in terms of being patched by the script or to be done manually based on the diff provided.

## Undercloud codebase changes

Heat and Neutron requires some code to be present in tripleo-heat-templates. These changes are not present in OSP-Director 13 yet. These changes are not present in OSP-Director 13 yet. The patch file will add the missing code to the tripleo-heat-templates.


## Overcloud image changes

Nuage VRS and metadata agent configuration files need to be created and populated with the required parameters. This can be achieved by a new puppet module, nuage-puppet-modules, that needs to be included on the overcloud image along with other required Nuage packages.

Since the typical deployment scenario of OSP Director assumes that all the packages are installed on the overcloud-full image, we need to patch the overcloud-full image with the following RPMs:

* nuage-metadata-agent
* selinux-policy-nuage
* nuage-puppet-modules-5.0 ([link](https://github.com/nuagenetworks/nuage-ospdirector/blob/OSPD13/image-patching/nuage-puppet-modules-5.0.x86_64.rpm)) 
* nuage-openvswitch (Nuage VRS)  

Also, we need to un-install OVS and Install VRS

* Un-install OVS
* Install VRS (nuage-openvswitch)

## Changes to openstack-tripleo-heat-templates

Some of the generic neutron.conf and nova.conf parameters need to be configured in the heat templates. Also, the metadata agent needs to be configured. The values of these parameters are dependent on the configuration of Nuage VSP. The "Sample Templates" section contains some 'probable' values for these parameters in files neutron-nuage-config.yaml and nova-nuage-config.yaml.


# Deployment steps

## Deploy undercloud

Start following Red Hat OSPD-12 [documentation](https://access.redhat.com/documentation/en-us/red_hat_openstack_platform/12/html/director_installation_and_usage/) from Chapter 1 till disabling all the repos in Chapter 4.

Now enable the below repos
```
sudo subscription-manager repos --enable=rhel-7-server-rpms --enable=rhel-7-server-extras-rpms --enable=rhel-7-server-rh-common-rpms --enable=rhel-ha-for-rhel-7-server-rpms 
```

Create a repo file dci.repo pointing to dci repo as shown below
```
[OSPD-13-DCI-Repo]
name=ospd-13-dci-repo
baseurl=<base-url>
enabled=1
gpgcheck=0
```

Again start following OSPD-12 [documentation](https://access.redhat.com/documentation/en-us/red_hat_openstack_platform/12/html/director_installation_and_usage/chap-installing_the_undercloud#sect-Registering_your_System) till the end of Chapter-4 and for extracting overcloud images use the below command.

`for i in /usr/share/rhosp-director-images/overcloud-full-latest-13.0.tar /usr/share/rhosp-director-images/ironic-python-agent-latest-13.0.tar; do tar -xvf $i; done`

The undercloud deployment should proceed as per the OSP Director documentation. Follow all the steps before the `openstack overcloud deploy` command.   

Note: If planning on using remote-registry for overcloud container images, you have to NAT the brctl-plane cidr on the undercloud as shown below. 

If undercloud-ip is 192.0.2.1 then you can directly run the below command to add the iptable rule to NAT that overcloud IP's

`iptables -A POSTROUTING -t nat -s 192.0.2.0/24 -j MASQUERADE`   

## Updating Undercloud codebase

The upstream changes that are not in OSP Director 13 yet, need to be applied to the undercloud codebase. These changes are provided in the diff file at [link](https://github.com/nuagenetworks/nuage-ospdirector/blob/OSPD13/tripleo-heat-templates-diff/). This contains the diff_OSPD13_8.0.2-0.20180327213843 file containing the differences that need to be applied. The steps for applying this patch are provided in the README [here](https://github.com/nuagenetworks/nuage-ospdirector/blob/OSPD13/tripleo-heat-templates-diff/README.md).


## Modify overcloud-full.qcow2 to include Nuage components

The installation of packages and un-installation of OVS can be done via this [script](https://github.com/nuagenetworks/nuage-ospdirector/blob/OSPD13/image-patching/stopgap-script/nuage_overcloud_full_patch.py).

The customer will receive all the RPMs and the script to patch the overcloud-full image with the RPMs. The user needs to create a local repo that is accessible from the machine that the script will run on and add all the RPMs to that repo. The machine also needs libguestfs-tools installed. 

The script syntax is:    
`python nuage_overcloud_full_patch.py --RhelUserName='<value>' --RhelPassword='<value>' --RepoName=Nuage --RepoBaseUrl=http://IP/reponame --DCIRepoBaseUrl=http://IP/reponame --RhelPool='<value>' --ImageName='<value>'  --Version=13`

This script takes in following input parameters:   
RhelUserName: User name for the RHEL subscription   
RhelPassword: Password for the RHEL subscription   
RhelPool: RHEL Pool to subscribe to for base packages   
RepoName: Name for the local repo hosting the Nuage RPMs   
RepoBaseUrl: Base URL for the repo hosting the Nuage RPMs   
DCIRepoBaseUrl: Base URL for the repo hosting the DCI RPMs   
ImageName: Name of the qcow2 image (overcloud-full.qcow2 for example)   
Version: OSP-Director version (13)    


## Preparing overcloud_images.yaml file

Find the local registry ip address and port which hosts the overcloud container images and create overcloud_images.yaml file under path /home/stack/templates/. Once you know the registry and release details, replace the <local-or-remote-registry-details> and <release> in sample file with those values and copy the contents to /home/stack/templates/overcloud_images.yaml file.

```
parameter_defaults:
  DockerAodhApiImage: <local-or-remote-registry-details>/rhosp13/openstack-aodh-api:<release>
  DockerAodhConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-aodh-api:<release>
  DockerAodhEvaluatorImage: <local-or-remote-registry-details>/rhosp13/openstack-aodh-evaluator:<release>
  DockerAodhListenerImage: <local-or-remote-registry-details>/rhosp13/openstack-aodh-listener:<release>
  DockerAodhNotifierImage: <local-or-remote-registry-details>/rhosp13/openstack-aodh-notifier:<release>
  DockerCeilometerCentralImage: <local-or-remote-registry-details>/rhosp13/openstack-ceilometer-central:<release>
  DockerCeilometerComputeImage: <local-or-remote-registry-details>/rhosp13/openstack-ceilometer-compute:<release>
  DockerCeilometerConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-ceilometer-central:<release>
  DockerCeilometerNotificationImage: <local-or-remote-registry-details>/rhosp13/openstack-ceilometer-notification:<release>
  DockerCinderApiImage: <local-or-remote-registry-details>/rhosp13/openstack-cinder-api:<release>
  DockerCinderBackupImage: <local-or-remote-registry-details>/rhosp13/openstack-cinder-backup:<release>
  DockerCinderConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-cinder-api:<release>
  DockerCinderSchedulerImage: <local-or-remote-registry-details>/rhosp13/openstack-cinder-scheduler:<release>
  DockerCinderVolumeImage: <local-or-remote-registry-details>/rhosp13/openstack-cinder-volume:<release>
  DockerClustercheckConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-mariadb:<release>
  DockerClustercheckImage: <local-or-remote-registry-details>/rhosp13/openstack-mariadb:<release>
  DockerCrondConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-cron:<release>
  DockerCrondImage: <local-or-remote-registry-details>/rhosp13/openstack-cron:<release>
  DockerGlanceApiConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-glance-api:<release>
  DockerGlanceApiImage: <local-or-remote-registry-details>/rhosp13/openstack-glance-api:<release>
  DockerGnocchiApiImage: <local-or-remote-registry-details>/rhosp13/openstack-gnocchi-api:<release>
  DockerGnocchiConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-gnocchi-api:<release>
  DockerGnocchiMetricdImage: <local-or-remote-registry-details>/rhosp13/openstack-gnocchi-metricd:<release>
  DockerGnocchiStatsdImage: <local-or-remote-registry-details>/rhosp13/openstack-gnocchi-statsd:<release>
  DockerHAProxyConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-haproxy:<release>
  DockerHAProxyImage: <local-or-remote-registry-details>/rhosp13/openstack-haproxy:<release>
  DockerHeatApiCfnConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-heat-api-cfn:<release>
  DockerHeatApiCfnImage: <local-or-remote-registry-details>/rhosp13/openstack-heat-api-cfn:<release>
  DockerHeatApiConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-heat-api:<release>
  DockerHeatApiImage: <local-or-remote-registry-details>/rhosp13/openstack-heat-api:<release>
  DockerHeatConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-heat-api:<release>
  DockerHeatEngineImage: <local-or-remote-registry-details>/rhosp13/openstack-heat-engine:<release>
  DockerHorizonConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-horizon:<release>
  DockerHorizonImage: <local-or-remote-registry-details>/rhosp13/openstack-horizon:<release>
  DockerIscsidConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-iscsid:<release>
  DockerIscsidImage: <local-or-remote-registry-details>/rhosp13/openstack-iscsid:<release>
  DockerKeystoneConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-keystone:<release>
  DockerKeystoneImage: <local-or-remote-registry-details>/rhosp13/openstack-keystone:<release>
  DockerMemcachedConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-memcached:<release>
  DockerMemcachedImage: <local-or-remote-registry-details>/rhosp13/openstack-memcached:<release>
  DockerMysqlClientConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-mariadb:<release>
  DockerMysqlConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-mariadb:<release>
  DockerMysqlImage: <local-or-remote-registry-details>/rhosp13/openstack-mariadb:<release>
  DockerNeutronApiImage: <local-or-remote-registry-details>/rhosp13/openstack-neutron-server:<release>
  DockerNeutronConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-neutron-server:<release>
  DockerNovaApiImage: <local-or-remote-registry-details>/rhosp13/openstack-nova-api:<release>
  DockerNovaComputeImage: <local-or-remote-registry-details>/rhosp13/openstack-nova-compute:<release>
  DockerNovaConductorImage: <local-or-remote-registry-details>/rhosp13/openstack-nova-conductor:<release>
  DockerNovaConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-nova-api:<release>
  DockerNovaConsoleauthImage: <local-or-remote-registry-details>/rhosp13/openstack-nova-consoleauth:<release>
  DockerNovaLibvirtConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-nova-compute:<release>
  DockerNovaLibvirtImage: <local-or-remote-registry-details>/rhosp13/openstack-nova-libvirt:<release>
  DockerNovaMetadataImage: <local-or-remote-registry-details>/rhosp13/openstack-nova-api:<release>
  DockerNovaPlacementConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-nova-placement-api:<release>
  DockerNovaPlacementImage: <local-or-remote-registry-details>/rhosp13/openstack-nova-placement-api:<release>
  DockerNovaSchedulerImage: <local-or-remote-registry-details>/rhosp13/openstack-nova-scheduler:<release>
  DockerNovaVncProxyImage: <local-or-remote-registry-details>/rhosp13/openstack-nova-novncproxy:<release>
  DockerOpenvswitchImage: <local-or-remote-registry-details>/rhosp13/openstack-neutron-openvswitch-agent
  DockerPankoApiImage: <local-or-remote-registry-details>/rhosp13/openstack-panko-api:<release>
  DockerPankoConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-panko-api:<release>
  DockerRabbitmqConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-rabbitmq:<release>
  DockerRabbitmqImage: <local-or-remote-registry-details>/rhosp13/openstack-rabbitmq:<release>
  DockerRedisConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-redis:<release>
  DockerRedisImage: <local-or-remote-registry-details>/rhosp13/openstack-redis:<release>
  DockerSwiftAccountImage: <local-or-remote-registry-details>/rhosp13/openstack-swift-account:<release>
  DockerSwiftConfigImage: <local-or-remote-registry-details>/rhosp13/openstack-swift-proxy-server:<release>
  DockerSwiftContainerImage: <local-or-remote-registry-details>/rhosp13/openstack-swift-container:<release>
  DockerSwiftObjectImage: <local-or-remote-registry-details>/rhosp13/openstack-swift-object:<release>
  DockerSwiftProxyImage: <local-or-remote-registry-details>/rhosp13/openstack-swift-proxy-server:<release>
```


## Building Docker Images

Download all files and folders from [here](https://github.com/nuagenetworks/nuage-ospdirector/tree/OSPD13/nuage-ospd13-dockerfiles) to undercloud machine.

Open nuage_docker_config.yaml and pass values to each keys. An example of this file is shown below.

```
Registry: <local-or-remote-registry-details>
OSPD_Version: 13
Release: <Release-Number>
EnableProxy: false
RepoBaseUrl: <base-url>
DockerImages: 'nuage-heat-api-cfn nuage-heat-api nuage-heat-engine nuage-horizon nuage-neutron-server'
```

where:   
Registry --> The Domain-Name or IP-Address:Port of Registry   
OSPD_Version --> Version of OSPD for which container images are build   
Release --> Release number of container image in Red Hat Registry   
EnableProxy --> To enable proxy or not   
RepoBaseUrl --> Repo which hosts all the required Nuage packages   
DockerImages --> Docker image names you want to build separated by space   


If the registry where the overcloud images are being hosted is an insecure registry, then append the registry IP and port to "INSECURE_REGISTRY" option in /etc/sysconfig/docker as shown below
```
INSECURE_REGISTRY="--insecure-registry <IP1:port1> --insecure-registry <IP2:port2>"
```

After the change reload the daemon and restart docker as shown below
```
systemctl daemon-reload
systemctl restart docker
```

Run the following comand to generate the Nuage Dockerfiles.

`python generate_nuage_dockerfiles.py nuage_docker_config.yaml`

Once dockerfiles are generated change the directory to nuage-dockerfiles and verify that all Nuage Dockerfiles are generated and present or not.

Run the below commands to build the Nuage docker images

```
By default on undercloud, local registry will be listening on port 8787.
Let us consider Undercloud IP as 192.0.2.1

#For Nuage Heat Engine
docker build -t <undercloud-ip>:8787/rhosp13/openstack-heat-engine:<release> -f nuage-heat-engine-dockerfile .

Example:
docker build -t 192.0.2.1:8787/rhosp13/openstack-heat-engine:<release> -f nuage-heat-engine-dockerfile .

#For Nuage Heat API and Heat API Cron because both these services point to the same docker image
docker build -t <undercloud-ip>:8787/rhosp13/openstack-heat-api:<release> -f nuage-heat-api-dockerfile .

Example:
docker build -t 192.0.2.1:8787/rhosp13/openstack-heat-api:<release> -f nuage-heat-api-dockerfile .

#For Nuage Heat API-CFN
docker build -t <undercloud-ip>:8787/rhosp13/openstack-heat-api-cfn:<release> -f nuage-heat-api-cfn-dockerfile .

Example:
docker build -t 192.0.2.1:8787/rhosp13/openstack-heat-api-cfn:<release> -f nuage-heat-api-cfn-dockerfile .

#For Nuage Horizon
docker build -t <undercloud-ip>:8787/rhosp13/openstack-horizon:<release> -f nuage-horizon-dockerfile .

Example:
docker build -t 192.0.2.1:8787/rhosp13/openstack-horizon:<release> -f nuage-horizon-dockerfile .

#For Nuage Neutron
docker build -t <undercloud-ip>:8787/rhosp13/openstack-neutron-server:<release> -f nuage-neutron-server-dockerfile .

Example:
docker build -t 192.0.2.1:8787/rhosp13/openstack-neutron-server:<release> -f nuage-neutron-server-dockerfile .
```


6) During the deployment, configure the Overcloud to use the Nuage container images instead of the Red Hat registry images by pushing the build Nuage container images to local registry.

```
docker push 192.0.2.1:8787/rhosp13/openstack-heat-engine:<release>
docker push 192.0.2.1:8787/rhosp13/openstack-heat-api:<release>
docker push 192.0.2.1:8787/rhosp13/openstack-heat-api-cfn:<release>
docker push 192.0.2.1:8787/rhosp13/openstack-horizon:<release>
docker push 192.0.2.1:8787/rhosp13/openstack-neutron-server:<release>
```

7) Change the file /home/stack/templates/overcloud_images.yaml to point the heat, horizon, neutron and their config docker images to one in the local registry.

```
DockerHeatApiCfnConfigImage: 192.0.2.1:8787/rhosp13/openstack-heat-api-cfn:<release>
DockerHeatApiCfnImage: 192.0.2.1:8787/rhosp13/openstack-heat-api-cfn:<release>
DockerHeatApiConfigImage: 192.0.2.1:8787/rhosp13/openstack-heat-api:<release>
DockerHeatApiImage: 192.0.2.1:8787/rhosp13/openstack-heat-api:<release>
DockerHeatConfigImage: 192.0.2.1:8787/rhosp13/openstack-heat-api:<release>
DockerHeatEngineImage: 192.0.2.1:8787/rhosp13/openstack-heat-engine:<release>
DockerHorizonConfigImage: 192.0.2.1:8787/rhosp13/openstack-horizon:<release>
DockerHorizonImage: 192.0.2.1:8787/rhosp13/openstack-horizon:<release>
DockerNeutronApiImage: 192.0.2.1:8787/rhosp13/openstack-neutron-server:<release>
DockerNeutronConfigImage: 192.0.2.1:8787/rhosp13/openstack-neutron-server:<release>
```


## Deploy undercloud

The undercloud deployment should proceed as per the OSP Director documentation. Follow all these steps before the `openstack overcloud deploy` command.


### Generate CMS ID

For an Openstack installation, a CMS (Cloud Management System) ID needs to be generated to configure with Nuage VSD installation. The assumption is that Nuage VSD and Nuage VSC are already running before overcloud is deployed. Nuage VSD should be licensed.

Steps to generate it:

* Copy the [folder](https://github.com/nuagenetworks/nuage-ospdirector/tree/OSPD13/generate-cms-id) to a machine that can reach VSD (typically the undercloud node)
* From the folder run the following command to generate CMS_ID:

```
python configure_vsd_cms_id.py --server <vsd-ip-address>:<vsd-port> --serverauth <vsd-username>:<vsd-password> --organization <vsd-organization> --auth_resource /me --serverssl True --base_uri /nuage/api/<vsp-version>"  
example command : 
python configure_vsd_cms_id.py --server 0.0.0.0:0 --serverauth username:password --organization organization --auth_resource /me --serverssl True --base_uri "/nuage/api/v5_0"
```

* The CMS ID will be displayed on the terminal as well as a copy of it will be stored in a file "cms_id.txt" in the same folder.
* This generated cms_id needs to be added to neutron-nuage-config.yaml template file for the parameter NeutronNuageCMSId.



## Overcloud Deployment commands

For OSP Director, tuskar deployment commands are recommended. But as part of Nuage integration effort, it was found that heat-templates provide more options and customization to overcloud deployment. The templates can be passed in "openstack overcloud deploy" command line options and can create or update an overcloud deployment.

### Non-HA

For Virtual deployment, need to add --libvirt-type parameter as:

**openstack overcloud deploy --templates --libvirt-type qemu -e /home/stack/templates/overcloud_images.yaml -e /home/stack/templates/node-info.yaml -e /home/stack/templates/docker-insecure-registry.yaml -e /usr/share/openstack-tripleo-heat-templates/environments/neutron-nuage-config.yaml -e /usr/share/openstack-tripleo-heat-templates/environments/nova-nuage-config.yaml --ntp-server _ntp-server_**

where:   
neutron-nuage-config.yaml is Controller specific parameter values   
nova-nuage-config.yaml is Compute specific parameter values   
docker-insecure-registry.yaml contains all local registry IPs and Ports for Insecure Registry parameter   
node-info.yaml is Information specifies count and flavor for Controller and Compute nodes.   

## Sample Templates


**neutron-nuage-config.yaml**

```
# A Heat environment file which can be used to enable a
# a Neutron Nuage backend on the controller, configured via puppet
resource_registry:
  OS::TripleO::Services::NeutronDhcpAgent: OS::Heat::None
  OS::TripleO::Services::NeutronL3Agent: OS::Heat::None
  OS::TripleO::Services::NeutronMetadataAgent: OS::Heat::None
  OS::TripleO::Services::NeutronOvsAgent: OS::Heat::None
  OS::TripleO::Services::ComputeNeutronOvsAgent: OS::Heat::None
  # Override the NeutronCorePlugin to use Nuage
  OS::TripleO::Docker::NeutronMl2PluginBase: OS::TripleO::Services::NeutronCorePluginML2Nuage

parameter_defaults:
  NeutronNuageNetPartitionName: 'Nuage_Partition_13'
  NeutronNuageVSDIp: '192.0.2.118:8443'
  NeutronNuageVSDUsername: 'csproot'
  NeutronNuageVSDPassword: 'csproot'
  NeutronNuageVSDOrganization: 'csp'
  NeutronNuageBaseURIVersion: 'v5_0'
  NeutronNuageCMSId: 'a91a28b8-28de-436b-a665-6d08a9346464'
  UseForwardedFor: true
  NeutronPluginMl2PuppetTags: 'neutron_plugin_ml2,neutron_plugin_nuage'
  NeutronServicePlugins: 'NuagePortAttributes,NuageAPI,NuageL3'
  NeutronDBSyncExtraParams: '--config-file /etc/neutron/neutron.conf --config-file /etc/neutron/plugins/ml2/ml2_conf.ini --config-file /etc/neutron/plugins/nuage/plugin.ini'
  NeutronTypeDrivers: 'vlan,vxlan,flat'
  NeutronNetworkType: 'vxlan'
  NeutronMechanismDrivers: 'nuage'
  NeutronPluginExtensions: 'nuage_subnet,nuage_port,port_security'
  NeutronFlatNetworks: '*'
  NeutronTunnelIdRanges: ''
  NeutronNetworkVLANRanges: ''
  NeutronVniRanges: '1001:2000'
  NovaOVSBridge: 'alubr0'
  NeutronMetadataProxySharedSecret: 'NuageNetworksSharedSecret'
  InstanceNameTemplate: 'inst-%08x'
  HeatEnginePluginDirs: ['/usr/lib/python2.7/site-packages/nuage-heat/']
  HorizonCustomizationModule: 'nuage_horizon.customization'
  HorizonVhostExtraParams:
    add_listen: true
    priority: 10
    access_log_format: '%a %l %u %t \"%r\" %>s %b \"%%{}{Referer}i\" \"%%{}{User-Agent}i\"'
    aliases: [{'alias': '%{root_url}/static/nuage', 'path': '/usr/lib/python2.7/site-packages/nuage_horizon/static'}, {'alias': '%{root_url}/static', 'path': '/usr/share/openstack-dashboard/static'}]
    directories: [{'path': '/usr/lib/python2.7/site-packages/nuage_horizon', 'options': ['FollowSymLinks'], 'allow_override': ['None'], 'require': 'all granted'}]
```



**nova-nuage-config.yaml for Virtual Setup**

```
# A Heat environment file which can be used to enable
# Nuage backend on the compute, configured via puppet
resource_registry:
  OS::TripleO::Services::ComputeNeutronCorePlugin: OS::TripleO::Services::ComputeNeutronCorePluginNuage

parameter_defaults:
  NuageActiveController: '192.0.2.119'
  NuageStandbyController: '0.0.0.0'
  NovaPCIPassthrough: ""
  NovaOVSBridge: 'alubr0'
  NovaComputeLibvirtType: 'qemu'
  NovaIPv6: False
  NuageMetadataProxySharedSecret: 'NuageNetworksSharedSecret'
  NuageNovaApiEndpoint: 'internalURL'
```


**docker-insecure-registry.yaml for 1 local registry**

```
parameter_defaults:
  DockerInsecureRegistryAddress: ['192.0.2.1:8787']
```


**docker-insecure-registry.yaml for 2 or more local registry**

```
parameter_defaults:
  DockerInsecureRegistryAddress: ['IP1:Port1','IP2:Port2']
```


**node-info.yaml for Non-HA**

```
# Compute and Controller count can be set here

parameter_defaults:
  ControllerCount: 1
  ComputeCount: 1
```


## Parameter details

This section described the details of the parameters specified in the template files. Also, the configuration files where these parameters are set and used. See OpenStack Pike user guide install section for more details.

### Parameters on the Neutron Controller

The following parameters are mapped to values in /etc/neutron/plugins/nuage/plugin.ini file on the neutron controller

```
NeutronNuageNetPartitionName
Maps to default_net_partition_name parameter
```
```
NeutronNuageVSDIp
Maps to server parameter
```
```
NeutronNuageVSDUsername
NeutronNuageVSDPassword
Maps to serverauth as username:password
```
```
NeutronNuageVSDOrganization
Maps to organization parameter
```
```
NeutronNuageBaseURIVersion
Maps to the version in base_uri as /nuage/api/<version>
```
```
NeutronNuageCMSId
Maps to the cms_id parameter
```
The following parameters are mapped to values in /etc/neutron/neutron.conf file on the neutron controller
```
NeutronCorePlugin
Maps to core_plugin parameter in [DEFAULT] section
```
```
NeutronServicePlugins
Maps to service_plugins parameter in [DEFAULT] section
```
The following parameters are mapped to values in /etc/nova/nova.conf file on the neutron controller
```
UseForwardedFor
Maps to use_forwarded_for parameter in [DEFAULT] section
```
```
NeutronMetadataProxySharedSecret
Maps to metadata_proxy_shared_secret parameter in [neutron] section
```
```
InstanceNameTemplate
Maps to instance_name_template parameter in [DEFAULT] section
```
The following parameters are mapped to values in /etc/neutron/plugins/ml2/ml2_conf.ini file on the neutron controller
```
NeutronNetworkType
Maps to tenant_network_types in [ml2] section
```
```
NeutronPluginExtensions
Maps to extension_drivers in [ml2] section
```
```
NeutronTypeDrivers
Maps to type_drivers in [ml2] section
```
```
NeutronMechanismDrivers
Maps to mechanism_drivers in [ml2] section
```
```
NeutronFlatNetworks
Maps to flat_networks parameter in [ml2_type_flat] section
```
```
NeutronTunnelIdRanges
Maps to tunnel_id_ranges in [ml2_type_gre] section
```
```
NeutronNetworkVLANRanges
Maps to network_vlan_ranges in [ml2_type_vlan] section
```
```
NeutronVniRanges
Maps to vni_ranges in [ml2_type_vxlan] section
```

The following parameters are used for setting/disabling services in undercloud's puppet code

```
OS::TripleO::Services::NeutronDHCPAgent
OS::TripleO::Services::NeutronL3Agent
OS::TripleO::Services::NeutronMetadataAgent
OS::TripleO::Services::NeutronOVSAgent
These parameters are used to disable the OpenStack default services as these are not used with Nuage integrated OpenStack cluster
```

The following parameter is used for setting values on the Controller using puppet code

```
NeutronNuageDBSyncExtraParams
String of extra command line parameters to append to the neutron-db-manage upgrade head command
```

### Parameters on the Nova Compute
The following parameters are mapped to values in /etc/default/openvswitch file on the nova compute

```
NuageActiveController
Maps to ACTIVE_CONTROLLER parameter
```
```
NuageStandbyController
Maps to STANDBY_CONTROLLER parameter
```
The following parameters are mapped to values in /etc/nova/nova.conf file on the nova compute
```
NovaOVSBridge
Maps to ovs_bridge parameter in [neutron] section
```
```
NovaComputeLibvirtType
Maps to virt_type parameter in [libvirt] section
```
```
NovaIPv6
Maps to use_ipv6 in [DEFAULT] section
```
The following parameters are mapped to values in /etc/default/nuage-metadata-agent file on the nova compute
```
NuageMetadataProxySharedSecret
Maps to METADATA_PROXY_SHARED_SECRET parameter. This need to match the setting in neutron controller above
```
```
NuageNovaApiEndpoint
Maps to NOVA_API_ENDPOINT_TYPE parameter. This needs to correspond to the setting for the Nova API endpoint as configured by OSP Director
```

### Parameter required for docker

```
DockerInsecureRegistryAddress
The IP Address and Port of an insecure docker namespace that will be configured in /etc/sysconfig/docker.
The value can be multiple addresses separated by commas.
```



# Appendix

### Issues and Resolution

#### 1. In case one or more of the overcloud deployed nodes is stopped

Then for the node that was shutdown
```
nova start <node_name> as in overcloud-controller-0 
```

Once the node is up, execute the following on the node
```
pcs cluster start --all
pcs status
```

If the services do not come up, then try
```
pcs resource cleanup
```

#### 2. If the following issue is hit while running the patching script

```

virt-customize: error: libguestfs error: could not create appliance through 
libvirt.

Try running qemu directly without libvirt using this environment variable:
export LIBGUESTFS_BACKEND=direct
```

Run the following command before executing the script
```
export LIBGUESTFS_BACKEND=direct
```

#### 3. No valid host found error while registering nodes

```
openstack baremetal import --json instackenv.json
No valid host was found. Reason: No conductor service registered which supports driver pxe_ipmitool. (HTTP 404)
```

Workaround: Install python package python-dracclient and restart ironic-conductor service. Then try the command again
```
sudo yum install -y python-dracclient
exit (go to root user)
systemctl restart openstack-ironic-conductor
su - stack (switch to stack user)
source stackrc (source stackrc)
```

#### 4. ironic nde-list shows Instance UUID even after deleting the stack
```
[stack@instack ~]$ heat stack-list
WARNING (shell) "heat stack-list" is deprecated, please use "openstack stack list" instead
+----+------------+--------------+---------------+--------------+
| id | stack_name | stack_status | creation_time | updated_time |
+----+------------+--------------+---------------+--------------+
+----+------------+--------------+---------------+--------------+
[stack@instack ~]$ nova list
+----+------+--------+------------+-------------+----------+
| ID | Name | Status | Task State | Power State | Networks |
+----+------+--------+------------+-------------+----------+
+----+------+--------+------------+-------------+----------+
[stack@instack ~]$ ironic node-list
+--------------------------------------+------+--------------------------------------+-------------+--------------------+-------------+
| UUID                                 | Name | Instance UUID                        | Power State | Provisioning State | Maintenance |
+--------------------------------------+------+--------------------------------------+-------------+--------------------+-------------+
| 9e57d620-3ec5-4b5e-96b1-bf56cce43411 | None | 1b7a6e50-3c15-4228-85d4-1f666a200ad5 | power off   | available          | False       |
| 88b73085-1c8e-4b6d-bd0b-b876060e2e81 | None | 31196811-ee42-4df7-b8e2-6c83a716f5d9 | power off   | available          | False       |
| d3ac9b50-bfe4-435b-a6f8-05545cd4a629 | None | 2b962287-6e1f-4f75-8991-46b3fa01e942 | power off   | available          | False       |
+--------------------------------------+------+--------------------------------------+-------------+--------------------+-------------+
```

Workaround: Manually remove instance_uuid reference
```
ironic node-update <node_uuid> remove instance_uuid
E.g. ironic node-update 9e57d620-3ec5-4b5e-96b1-bf56cce43411 remove instance_uuid
```