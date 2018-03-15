# Introduction

This document outlines the architecture of the integration project of using ML2 with Nuage as mechanism driver with OSP Director 12

# Nuage OSP Director 12 Integration with ML2

This document will focus on providing the information required to add and configure ML2 and Nuage.

The OSP Director is an image based installer. It uses a single image (named overcloud-full.qcow2) that is deployed on the Controller and Compute machines belonging to the overcloud OpenStack cluster. This image contains all the packages that are needed during the deployment. The deployment will pull required container images and creates the configuration files and databases required by the different services and starts the containers in the correct order. Typically, there is no new software installation during the deployment phase. The packages/files required by ML2 will be added to this image as well.

The OSP Director architecture allows partners to create new templates to expose parameters specific to their modules and then the templates can be passed to the `openstack ovecloud deploy` command during the deployment. Additionally, changes to the puppet [manifests](http://git.openstack.org/cgit/openstack/tripleo-heat-templates/tree/puppet) are required to handle the new values in the Hiera database and act on them to deploy the partner software. ML2 options will be added to the existing Nuage templates.

The OSP Director also allows partners to build their own custom container images and use their images instead of default container images in the overcloud deployment.


# Integration of Nuage VSP with OSP Director

For OSP Director 12, few changes are required, both for the overcloud-full.qcow2 image and the undercloud codebase as well. These changes are mentioned below and have been separated out in terms of being patched by the script or to be done manually based on the diff provided.

## Undercloud codebase changes

Heat, Horizon and SR-IOV requires some code to be present in tripleo-heat-templates. These changes are not present in OSP-Director 12 yet. The patch file will add the missing code to the tripleo-heat-templates.

## Overcloud image changes

The changes required to modify heat.conf for Nuage Heat Plugin, is upstreamed at [this review](https://review.openstack.org/#/c/536628/). This review contains new code in manifests/heat directory with the associated tests and custom resources. ID: https://review.openstack.org/#/c/536628/. This change is not in OSP-Director 12 yet. The patching script mentioned below will take care of this change.

The changes required to nova.conf for Nuage Nova Extensions Plugin, is still being reviewed at [this review](https://review.openstack.org/#/c/544785/). This review contains new code in manifests/nova directory with the associated tests and custom resources. ID: https://review.openstack.org/#/c/544785/. This change is not in OSP-Director 12 yet. The patching script mentioned below will take care of this change.

Additionally, Nuage VRS and metadata agent configuration files need to be created and populated with the required parameters. This can be achieved by a new puppet module, nuage-puppet-modules, that needs to be included on the overcloud image along with other required Nuage packages.

Since the typical deployment scenario of OSP Director assumes that all the packages are installed on the overcloud-full image, we need to patch the overcloud-full image with the following RPMs:

* nuage-openstack-neutron
* nuage-openstack-neutronclient
* nuage-metadata-agent
* selinux-policy-nuage
* nuage-puppet-modules-4.0 ([link](https://github.com/nuagenetworks/nuage-ospdirector/blob/ML2-SRIOV/image-patching/nuage-puppet-modules-4.0.x86_64.rpm)) 
* nuage-openvswitch (Nuage VRS)  

Also, we need to un-install OVS and Install VRS

* Un-install OVS
* Install VRS (nuage-openvswitch)

## Changes to openstack-tripleo-heat-templates

Some of the generic neutron.conf and nova.conf parameters need to be configured in the heat templates. Also, the metadata agent needs to be configured. The values of these parameters are dependent on the configuration of Nuage VSP. The "Sample Templates" section contains some 'probable' values for these parameters in files neutron-nuage-config.yaml and nova-nuage-config.yaml.


# Deployment steps

## Deploy undercloud

The undercloud deployment should proceed as per the OSP Director documentation. Follow all the steps before the `openstack overcloud deploy` command.

## Updating Undercloud codebase

The upstream changes that are not in OSP Director 12 yet, need to be applied to the undercloud codebase. These changes are provided in the diff file at [link](https://github.com/nuagenetworks/nuage-ospdirector/blob/ML2-SRIOV/tripleo-heat-templates-diff/diff_OSPD-12). This contains the diff_OSPD-12 file containing the differences that need to be applied. The steps for applying this patch are provided in the README [here](https://github.com/nuagenetworks/nuage-ospdirector/blob/ML2-SRIOV/tripleo-heat-templates-diff/README.md).

## Modify overcloud-full.qcow2 to include Nuage components

The installation of packages and un-installation of OVS can be done via this [script](https://github.com/nuagenetworks/nuage-ospdirector/blob/ML2-SRIOV/image-patching/stopgap-script/nuage_overcloud_full_patch_12.py).

Since the files required for configuring nova-patch and heat-plugin are not in the OSP-Director codebase the changes can be added to the image using the same [script](https://github.com/nuagenetworks/nuage-ospdirector/blob/ML2-SRIOV/image-patching/stopgap-script/nuage_overcloud_full_patch_12.py). Copy the directory containing the 12_files and the script at [link](https://github.com/nuagenetworks/nuage-ospdirector/tree/ML2-SRIOV/image-patching/stopgap-script).

The customer will receive all the RPMs and the script to patch the overcloud-full image with the RPMs. The user needs to create a local repo that is accessible from the machine that the script will run on and add all the RPMs to that repo. The machine also needs libguestfs-tools installed. 

The script syntax is:    
`python nuage_overcloud_full_patch_12.py --RhelUserName='<value>' --RhelPassword='<value>' --RepoName=Nuage --RepoBaseUrl=http://IP/reponame --RhelPool='<value>' --ImageName='<value>'  --Version=12`

This script takes in following input parameters:   
RhelUserName: User name for the RHEL subscription   
RhelPassword: Password for the RHEL subscription   
RhelPool: RHEL Pool to subscribe to for base packages   
RepoName: Name for the local repo hosting the Nuage RPMs   
RepoBaseUrl: Base URL for the repo hosting the Nuage RPMs   
ImageName: Name of the qcow2 image (overcloud-full.qcow2 for example)   
Version: OSP-Director version (12)    


## Building Docker Images


On Undercloud, create a directory named Nuage-OSPD-Dockerfiles on undercloud and copy all dockerfiles and nuage.repo file from this [link](https://github.com/nuagenetworks/nuage-ospdirector/tree/ML2-SRIOV/nuage-ospd12-dockerfiles) to Nuage-OSPD-Dockerfiles.

On the undercloud, follow Red Hat documentation and configure overcloud to use a registry. Using the registry, generate /home/stack/templates/overcloud_images.yaml environment file, which contains container images location. Using this environment file, get the release number to which container images are pointed to. 

```
DockerAodhApiImage: registry.access.redhat.com/rhosp12/openstack-aodh-api:<release>
example:
DockerAodhApiImage: registry.access.redhat.com/rhosp12/openstack-aodh-api:12.0-20180104.2
```

For all dockerfiles in Nuage-OSPD-Dockerfiles, change the release of the docker base image, to point to the same release as in /home/stack/templates/overcloud_images.yaml. An example is shown below

```
FROM <docker-image-name>:<release>
example:
FROM registry.access.redhat.com/rhosp12/openstack-heat-engine:12.0-20180104.2
```

Point the baseurl in nuage.repo to the url of Nuage repo which hosts all the required Nuage packages.

```
baseurl = <baseurl>
```

Run the below commands to build the Nuage docker images

```
#For Nuage Heat Engine
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-heat-engine:<release> -f nuage-heat-engine-dockerfile .
example:
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-heat-engine:12.0-20180104.2 -f nuage-heat-engine-dockerfile .

#For Nuage Heat API and Heat API Cron because both these services point to the same docker image
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-heat-api:<release> -f nuage-heat-api-dockerfile .
example:
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-heat-api:12.0-20180104.2 -f nuage-heat-api-dockerfile .

#For Nuage Heat API-CFN
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-heat-api-cfn:<release> -f nuage-heat-api-cfn-dockerfile .
example:
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-heat-api-cfn:12.0-20180104.2 -f nuage-heat-api-cfn-dockerfile .

#For Nuage Horizon
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-horizon:<release> -f nuage-horizon-dockerfile .
example:
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-horizon:12.0-20180104.2 -f nuage-horizon-dockerfile .


Replace <machine-ip:port> with IP of machine and port on which local registry is listening.   
For example, if local registry is listening on port 4000 on the machine with IP 0.0.0.0, then it will be 0.0.0.0:4000
```
 
During deployment, to make overcloud use Nuage container images rather than Red Hat registry images, a local registry has to be created on undercloud. The command to create a local registry is

```
docker run -d --name registry --restart=always -p 4000:5000 -v registry:/var/lib/registry registry:2   

The local registry on the undercloud can be mapped to on any free port in this example local registry is listening on 4000.
```

Below configuration changes are needed to push the container images into local registry.

* Create or modify /etc/sysconfig/docker to include the following line

```
INSECURE_REGISTRY=”--insecure-registry machine_ip:4000”
example:
INSECURE_REGISTRY=”--insecure-registry 0.0.0.0:4000”
```

* Modify /etc/systemd/system/docker.service/99-unset-mountflags.conf to include /etc/sysconfig/docker as EnvironmentFile.

```
[Service]
EnvironmentFile=/etc/sysconfig/docker
```

* Run the following two commands to make the changes take affect.

```
systemctl daemon-reload
systemctl restart docker
```

To push the images into local registry run the below commands

```
docker push <machine-ip>:port/rhosp12/openstack-nuage-heat-engine:<release>
docker push <machine-ip:port>/rhosp12/openstack-nuage-heat-api:<release>
docker push <machine-ip:port>/rhosp12/openstack-nuage-heat-api-cfn:<release>
docker push <machine-ip>:port/rhosp12/openstack-nuage-horizon:<release>  
```

Change the file /home/stack/templates/overcloud_images.yaml to point the heat, horizon and their config docker images to one in the local registry.

```
DockerHeatApiCfnConfigImage: 0.0.0.0:4000/rhosp12/openstack-nuage-heat-api-cfn:12.0-20180104.2
DockerHeatApiCfnImage: 0.0.0.0:4000/rhosp12/openstack-nuage-heat-api-cfn:12.0-20180104.2
DockerHeatApiConfigImage: 0.0.0.0:4000/rhosp12/openstack-nuage-heat-api:12.0-20180104.2
DockerHeatApiImage: 0.0.0.0:4000/rhosp12/openstack-nuage-heat-api:12.0-20180104.2
DockerHeatConfigImage: 0.0.0.0:4000/rhosp12/openstack-nuage-heat-api:12.0-20180104.2
DockerHeatEngineImage: 0.0.0.0:4000/rhosp12/openstack-nuage-heat-engine:12.0-20180104.2 
DockerHorizonConfigImage: 0.0.0.0:4000/rhosp12/openstack-nuage-horizon:12.0-20180104.2
DockerHorizonImage: 0.0.0.0:4000/rhosp12/openstack-nuage-horizon:12.0-20180104.2 
```


## Deploy undercloud

The undercloud deployment should proceed as per the OSP Director documentation. Follow all these steps before the `openstack overcloud deploy` command.


### Generate CMS ID

For an Openstack installation, a CMS (Cloud Management System) ID needs to be generated to configure with Nuage VSD installation. The assumption is that Nuage VSD and Nuage VSC are already running before overcloud is deployed. Nuage VSD should be licensed.

Steps to generate it:

* Copy the [folder](https://github.com/nuagenetworks/nuage-ospdirector/tree/ML2-SRIOV/generate-cms-id) to a machine that can reach VSD (typically the undercloud node)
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

For non-HA overcloud deployment, following command was used for deploying with Nuage:

**openstack overcloud deploy --templates -e /home/stack/templates/overcloud_images.yaml -e /home/stack/templates/node-info.yaml -e /home/stack/templates/docker-insecure-registry.yaml -e /usr/share/openstack-tripleo-heat-templates/environments/neutron-nuage-config.yaml -e /usr/share/openstack-tripleo-heat-templates/environments/nova-nuage-config.yaml --ntp-server _ntp-server_**

For Virtual deployment, need to add --libvirt-type parameter as:

**openstack overcloud deploy --templates --libvirt-type qemu -e /home/stack/templates/overcloud_images.yaml -e /home/stack/templates/node-info.yaml -e /home/stack/templates/docker-insecure-registry.yaml -e /usr/share/openstack-tripleo-heat-templates/environments/neutron-nuage-config.yaml -e /usr/share/openstack-tripleo-heat-templates/environments/nova-nuage-config.yaml --ntp-server _ntp-server_**

where:   
neutron-nuage-config.yaml is Controller specific parameter values   
nova-nuage-config.yaml is Compute specific parameter values      
docker-insecure-registry.yaml is IP and Port for Insecure Registry parameter   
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
  OS::TripleO::Services::NeutronCorePlugin: OS::TripleO::Services::NeutronCorePluginML2Nuage

parameter_defaults:
  NeutronNuageNetPartitionName: 'Nuage_Partition_12'
  NeutronNuageVSDIp: '192.0.2.118:8443'
  NeutronNuageVSDUsername: 'csproot'
  NeutronNuageVSDPassword: 'csproot'
  NeutronNuageVSDOrganization: 'csp'
  NeutronNuageBaseURIVersion: 'v5_0'
  NeutronNuageCMSId: 'a91a28b8-28de-436b-a665-6d08a9346464'
  UseForwardedFor: true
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
  NovaPatchConfigMonkeyPatch: false
  NovaPatchConfigMonkeyPatchModules: ''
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


**nova-nuage-config.yaml for Baremetal Setup**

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
  NovaComputeLibvirtType: 'kvm'
  NovaIPv6: False
  NuageMetadataProxySharedSecret: 'NuageNetworksSharedSecret'
  NuageNovaApiEndpoint: 'internalURL'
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


**docker-insecure-registry.yaml**

```
parameter_defaults:
  DockerInsecureRegistryAddress: ['0.0.0.0:4000']
```

**Parameter in docker-insecure-registry.yaml**

```
DockerInsecureRegistryAddress
The IP Address and Port of an insecure docker namespace that will be configured in /etc/sysconfig/docker.
The value can be multiple addresses separated by commas.
```

**node-info.yaml**

```
# Compute and Controller count can be set here

parameter_defaults:
  ControllerCount: 1
  ComputeCount: 3
```


# Appendix

## ML2 and SRIOV

This feature allows an OpenStack installation to support Single Root I/O Virtualization (SR-IOV)-attached VMs (https://wiki.openstack.org/wiki/SR-IOV-Passthrough-For-Networking) with VSP-managed VMs on the same KVM hypervisor cluster. It provides a Nuage ML2 mechanism driver that coexists with the sriovnicswitch mechanism driver.

Neutron ports attached through SR-IOV are configured by the sriovnicswitch mechanism driver. Neutron ports attached to Nuage VSD-managed networks are configured by the Nuage ML2 mechanism driver.

Build Nova container images with Nuage nova extensions package.

```
#For Nova API and Nova Metadata because both these services point to the same docker image
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-nova-api:<release> -f nuage-nova-api-dockerfile .
example:
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-nova-api:12.0-20180104.2 -f nuage-nova-api-dockerfile .

#For Nova Conductor
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-nova-conductor:<release> -f nuage-nova-conductor-dockerfile .
example:
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-nova-conductor:12.0-20180104.2 -f nuage-nova-conductor-dockerfile .

#For Nova Scheduler
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-nova-scheduler:<release> -f nuage-nova-scheduler-dockerfile .
example:
docker build -t <machine-ip:port>/rhosp12/openstack-nuage-nova-scheduler:12.0-20180104.2 -f nuage-nova-scheduler-dockerfile .

Replace <machine-ip:port> with IP of machine and port on which local registry is listening.   
For example, if local registry is listening on port 4000 on the machine with IP 0.0.0.0, then it will be 0.0.0.0:4000
```

Push the docker images to local registry

```
docker push <machine-ip>:port/rhosp12/openstack-nuage-nova-api:<release> 
docker push <machine-ip>:port/rhosp12/openstack-nuage-nova-conductor:<release> 
docker push <machine-ip>:port/rhosp12/openstack-nuage-nova-scheduler:<release> 
example:
docker push 0.0.0.0:4000/rhosp12/openstack-nuage-nova-api:12.0-20180104.2
```

Change the file /home/stack/templates/overcloud_images.yaml to point the heat, horizon, nova-api, nova-metadata, nova-conductor, nova-scheduler and their config docker images to one in the local registry.

```
DockerHeatApiCfnConfigImage: 0.0.0.0:4000/rhosp12/openstack-nuage-heat-api-cfn:12.0-20180104.2
DockerHeatApiCfnImage: 0.0.0.0:4000/rhosp12/openstack-nuage-heat-api-cfn:12.0-20180104.2
DockerHeatApiConfigImage: 0.0.0.0:4000/rhosp12/openstack-nuage-heat-api:12.0-20180104.2
DockerHeatApiImage: 0.0.0.0:4000/rhosp12/openstack-nuage-heat-api:12.0-20180104.2
DockerHeatConfigImage: 0.0.0.0:4000/rhosp12/openstack-nuage-heat-api:12.0-20180104.2
DockerHeatEngineImage: 0.0.0.0:4000/rhosp12/openstack-nuage-heat-engine:12.0-20180104.2 
DockerHorizonConfigImage: 0.0.0.0:4000/rhosp12/openstack-nuage-horizon:12.0-20180104.2
DockerHorizonImage: 0.0.0.0:4000/rhosp12/openstack-nuage-horizon:12.0-20180104.2
DockerNovaApiImage: 0.0.0.0:4000/rhosp12/openstack-nuage-nova-api:12.0-20180104.2 
DockerNovaConductorImage: 0.0.0.0:4000/rhosp12/openstack-nuage-nova-conductor:12.0-20180104.2
DockerNovaConfigImage: 0.0.0.0:4000/rhosp12/openstack-nuage-nova-api:12.0-20180104.2 
DockerNovaMetadataImage: 0.0.0.0:4000/rhosp12/openstack-nuage-nova-api:12.0-20180104.2 
DockerNovaSchedulerImage: 0.0.0.0:4000/rhosp12/openstack-nuage-nova-scheduler:12.0-20180104.2
```

## Overcloud Deploy Commands with SRIOV

### Non-HA

For non-HA overcloud deployment, following command was used for deploying with Nuage:

**openstack overcloud deploy --templates -e /home/stack/templates/overcloud_images.yaml -e /home/stack/templates/node-info.yaml -e /home/stack/templates/docker-insecure-registry.yaml -e /usr/share/openstack-tripleo-heat-templates/environments/neutron-nuage-config.yaml -e /usr/share/openstack-tripleo-heat-templates/environments/nova-nuage-config.yaml -e /home/stack/templates/neutron-sriov.yaml --ntp-server _ntp-server_**

For Virtual deployment, need to add --libvirt-type parameter as:

**openstack overcloud deploy --templates --libvirt-type qemu -e /home/stack/templates/overcloud_images.yaml -e /home/stack/templates/node-info.yaml -e /home/stack/templates/docker-insecure-registry.yaml -e /usr/share/openstack-tripleo-heat-templates/environments/neutron-nuage-config.yaml -e /usr/share/openstack-tripleo-heat-templates/environments/nova-nuage-config.yaml -e /home/stack/templates/neutron-sriov.yaml --ntp-server _ntp-server_**

where:   
neutron-nuage-config.yaml is Controller specific parameter values   
nova-nuage-config.yaml is Compute specific parameter values   
neutron-sriov.config is SR-IOV specific parameter values   
docker-insecure-registry.yaml is IP and Port for Insecure Registry parameter   
node-info.yaml is Information specifies count and flavor for Controller and Compute nodes.   

### Sample Templates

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
  OS::TripleO::Services::NeutronCorePlugin: OS::TripleO::Services::NeutronCorePluginML2Nuage

parameter_defaults:
  NeutronNuageNetPartitionName: 'Nuage_Partition_12'
  NeutronNuageVSDIp: '192.0.2.118:8443'
  NeutronNuageVSDUsername: 'csproot'
  NeutronNuageVSDPassword: 'csproot'
  NeutronNuageVSDOrganization: 'csp'
  NeutronNuageBaseURIVersion: 'v5_0'
  NeutronNuageCMSId: 'a91a28b8-28de-436b-a665-6d08a9346464'
  UseForwardedFor: true
  NeutronServicePlugins: 'NuagePortAttributes,NuageAPI,NuageL3,,trunk,NuageNetTopology'
  NeutronDBSyncExtraParams: '--config-file /etc/neutron/neutron.conf --config-file /etc/neutron/plugins/ml2/ml2_conf.ini --config-file /etc/neutron/plugins/nuage/plugin.ini'
  NeutronTypeDrivers: 'vlan,vxlan,flat'
  NeutronNetworkType: 'vxlan'
  NeutronMechanismDrivers: ['nuage','nuage_sriov','sriovnicswitch']
  NeutronPluginExtensions: 'nuage_subnet,nuage_port,port_security'
  NeutronFlatNetworks: '*'
  NeutronTunnelIdRanges: '1:1000'
  NeutronNetworkVLANRanges: 'physnet1:2:100,physnet2:2:100'
  NeutronVniRanges: '1001:2000'
  MonkeyPatchEnable: true
  NovaPatchConfigMonkeyPatch: true
  NovaPatchConfigMonkeyPatchModules: 'nova.network.neutronv2.api:nuage_nova_extensions.nova.network.neutronv2.api.decorator'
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


**nova-nuage-config.yaml for Baremetal Setup**

```
# A Heat environment file which can be used to enable
# Nuage backend on the compute, configured via puppet
resource_registry:
  OS::TripleO::Services::ComputeNeutronCorePlugin: OS::TripleO::Services::ComputeNeutronCorePluginNuage

parameter_defaults:
  NuageActiveController: '192.0.2.119'
  NuageStandbyController: '0.0.0.0'
  NovaPCIPassthrough: "[{\"devname\":\"eno2\",\"physical_network\":\"physnet1\"},{\"devname\":\"eno3\",\"physical_network\":\"physnet2\"}]"
  NovaOVSBridge: 'alubr0'
  NovaComputeLibvirtType: 'kvm'
  NovaIPv6: False
  NuageMetadataProxySharedSecret: 'NuageNetworksSharedSecret'
  NuageNovaApiEndpoint: 'internalURL'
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
  NovaPCIPassthrough: "[{\"devname\":\"eno2\",\"physical_network\":\"physnet1\"},{\"devname\":\"eno3\",\"physical_network\":\"physnet2\"}]"
  NovaOVSBridge: 'alubr0'
  NovaComputeLibvirtType: 'qemu'
  NovaIPv6: False
  NuageMetadataProxySharedSecret: 'NuageNetworksSharedSecret'
  NuageNovaApiEndpoint: 'internalURL'
```


**neutron-sriov.yaml**

```
## A Heat environment that can be used to deploy SR-IOV
resource_registry:
  OS::TripleO::Services::NeutronSriovAgent: /usr/share/openstack-tripleo-heat-templates/puppet/services/neutron-sriov-agent.yaml

parameter_defaults:
  # Add PciPassthroughFilter to the scheduler default filters
  NovaSchedulerDefaultFilters: ['RetryFilter','AvailabilityZoneFilter','RamFilter','ComputeFilter','ComputeCapabilitiesFilter','ImagePropertiesFilter','ServerGroupAntiAffinityFilter','ServerGroupAffinityFilter','PciPassthroughFilter']
  NovaSchedulerAvailableFilters: ['nova.scheduler.filters.all_filters']

  # Provide the vendorid:productid of the VFs
  NeutronSupportedPCIVendorDevs: ['8086:154c','8086:10ca','8086:1520']
  NeutronPhysicalDevMappings: "datacentre:eno2,physnet2:eno3"

  # Number of VFs that needs to be configured for a physical interface
  NeutronSriovNumVFs: "eno2:5,eno3:7"
```