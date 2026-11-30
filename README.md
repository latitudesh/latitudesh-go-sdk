# latitudesh-go-sdk

[![Integration Tests](https://github.com/latitudesh/latitudesh-go-sdk/actions/workflows/sdk_integration_tests.yaml/badge.svg)](https://github.com/latitudesh/latitudesh-go-sdk/actions/workflows/sdk_integration_tests.yaml)
[![Go Report Card](https://goreportcard.com/badge/github.com/latitudesh/latitudesh-go-sdk)](https://goreportcard.com/report/github.com/latitudesh/latitudesh-go-sdk)
[![Go Reference](https://pkg.go.dev/badge/github.com/latitudesh/latitudesh-go-sdk.svg)](https://pkg.go.dev/github.com/latitudesh/latitudesh-go-sdk)
[![License](https://img.shields.io/github/license/latitudesh/latitudesh-go-sdk)](LICENSE)

<!-- Start Summary [summary] -->
## Summary

Latitude.sh API: The Latitude.sh API is a RESTful API to manage your Latitude.sh account. It allows you to perform the same actions as the Latitude.sh dashboard.
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [latitudesh-go-sdk](#latitudesh-go-sdk)
  * [SDK Installation](#sdk-installation)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Pagination](#pagination)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Special Types](#special-types)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

To add the SDK as a dependency to your project:
```bash
go get github.com/latitudesh/latitudesh-go-sdk
```
<!-- End SDK Installation [installation] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```go
package main

import (
	"context"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"log"
	"os"
)

func main() {
	ctx := context.Background()

	s := latitudeshgosdk.New(
		latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
	)

	res, err := s.APIKeys.List(ctx)
	if err != nil {
		log.Fatal(err)
	}
	if res.APIKeys != nil {
		// handle response
	}
}

```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name     | Type   | Scheme  | Environment Variable |
| -------- | ------ | ------- | -------------------- |
| `Bearer` | apiKey | API key | `LATITUDESH_BEARER`  |

You can configure it using the `WithSecurity` option when initializing the SDK client instance. For example:
```go
package main

import (
	"context"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"log"
	"os"
)

func main() {
	ctx := context.Background()

	s := latitudeshgosdk.New(
		latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
	)

	res, err := s.APIKeys.List(ctx)
	if err != nil {
		log.Fatal(err)
	}
	if res.APIKeys != nil {
		// handle response
	}
}

```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [ApiKeys](docs/sdks/apikeys/README.md)

* [List](docs/sdks/apikeys/README.md#list) - List API keys
* [Create](docs/sdks/apikeys/README.md#create) - Create API key
* [Update](docs/sdks/apikeys/README.md#update) - Rotate API key
* [Delete](docs/sdks/apikeys/README.md#delete) - Delete API key
* [UpdateAPIKey](docs/sdks/apikeys/README.md#updateapikey) - Update API key settings

### [BaselinesPreview](docs/sdks/baselinespreview/README.md)

* [GetBaselines](docs/sdks/baselinespreview/README.md#getbaselines) - List baselines
* [CreateBaseline](docs/sdks/baselinespreview/README.md#createbaseline) - Create baseline
* [GetBaseline](docs/sdks/baselinespreview/README.md#getbaseline) - Retrieve baseline
* [DestroyBaseline](docs/sdks/baselinespreview/README.md#destroybaseline) - Delete baseline

### [Billing](docs/sdks/billing/README.md)

* [ListUsage](docs/sdks/billing/README.md#listusage) - Retrieve billing usage

### [BlockStorage](docs/sdks/blockstorage/README.md)

* [ListVolumes](docs/sdks/blockstorage/README.md#listvolumes) - List volumes
* [CreateVolume](docs/sdks/blockstorage/README.md#createvolume) - Create volume
* [RetrieveVolume](docs/sdks/blockstorage/README.md#retrievevolume) - Retrieve volume
* [DeleteVolume](docs/sdks/blockstorage/README.md#deletevolume) - Delete volume
* [UpdateVolume](docs/sdks/blockstorage/README.md#updatevolume) - Update volume
* [~~MountVolume~~](docs/sdks/blockstorage/README.md#mountvolume) - Mount volume (deprecated) :warning: **Deprecated**
* [MapVolume](docs/sdks/blockstorage/README.md#mapvolume) - Map volume
* [UnmapVolume](docs/sdks/blockstorage/README.md#unmapvolume) - Unmap volume

### [Clusters](docs/sdks/clusters/README.md)

* [GetProjectClusterRequirements](docs/sdks/clusters/README.md#getprojectclusterrequirements) - Get cluster requirements
* [UpdateProjectClusterRequirements](docs/sdks/clusters/README.md#updateprojectclusterrequirements) - Change cluster requirements
* [SignProjectClusterRequirements](docs/sdks/clusters/README.md#signprojectclusterrequirements) - Sign cluster requirements
* [GetProjectClusterRequirementSignoffs](docs/sdks/clusters/README.md#getprojectclusterrequirementsignoffs) - List cluster requirement sign-offs
* [GetProjectClusterNodeGroups](docs/sdks/clusters/README.md#getprojectclusternodegroups) - List cluster node groups
* [CreateProjectClusterNodeGroup](docs/sdks/clusters/README.md#createprojectclusternodegroup) - Create a cluster node group
* [DeleteProjectClusterNodeGroup](docs/sdks/clusters/README.md#deleteprojectclusternodegroup) - Delete a cluster node group
* [UpdateProjectClusterNodeGroup](docs/sdks/clusters/README.md#updateprojectclusternodegroup) - Update a cluster node group

### [ElasticIps](docs/sdks/elasticips/README.md)

* [ListElasticIps](docs/sdks/elasticips/README.md#listelasticips) - List Elastic IPs
* [CreateElasticIP](docs/sdks/elasticips/README.md#createelasticip) - Create an Elastic IP
* [GetElasticIP](docs/sdks/elasticips/README.md#getelasticip) - Retrieve an Elastic IP
* [DeleteElasticIP](docs/sdks/elasticips/README.md#deleteelasticip) - Release an Elastic IP
* [UpdateElasticIP](docs/sdks/elasticips/README.md#updateelasticip) - Move an Elastic IP
* [ListElasticIPBgpSessions](docs/sdks/elasticips/README.md#listelasticipbgpsessions) - List BGP sessions
* [CreateElasticIPBgpSession](docs/sdks/elasticips/README.md#createelasticipbgpsession) - Create a BGP session
* [GetElasticIPBgpSession](docs/sdks/elasticips/README.md#getelasticipbgpsession) - Retrieve a BGP session
* [DeleteElasticIPBgpSession](docs/sdks/elasticips/README.md#deleteelasticipbgpsession) - Delete a BGP session

### [Events](docs/sdks/events/README.md)

* [List](docs/sdks/events/README.md#list) - List events

### [FilesystemStorage](docs/sdks/filesystemstorage/README.md)

* [CreateFilesystem](docs/sdks/filesystemstorage/README.md#createfilesystem) - Create filesystem
* [ListFilesystems](docs/sdks/filesystemstorage/README.md#listfilesystems) - List filesystems
* [DeleteFilesystem](docs/sdks/filesystemstorage/README.md#deletefilesystem) - Delete filesystem
* [UpdateFilesystem](docs/sdks/filesystemstorage/README.md#updatefilesystem) - Update filesystem
* [GetFilesystemAttachment](docs/sdks/filesystemstorage/README.md#getfilesystemattachment) - Get filesystem attachment
* [AttachFilesystem](docs/sdks/filesystemstorage/README.md#attachfilesystem) - Attach filesystem to server
* [DetachFilesystem](docs/sdks/filesystemstorage/README.md#detachfilesystem) - Detach filesystem from server

### [Firewalls](docs/sdks/firewalls/README.md)

* [GetAllFirewallAssignments](docs/sdks/firewalls/README.md#getallfirewallassignments) - List firewall assignments
* [Create](docs/sdks/firewalls/README.md#create) - Create firewall
* [List](docs/sdks/firewalls/README.md#list) - List firewalls
* [Get](docs/sdks/firewalls/README.md#get) - Retrieve firewall
* [Update](docs/sdks/firewalls/README.md#update) - Update firewall
* [Delete](docs/sdks/firewalls/README.md#delete) - Delete firewall
* [ListAssignments](docs/sdks/firewalls/README.md#listassignments) - Firewall assignments
* [DeleteAssignment](docs/sdks/firewalls/README.md#deleteassignment) - Delete assignment

### [Firewalls.Assignments](docs/sdks/assignments/README.md)

* [Create](docs/sdks/assignments/README.md#create) - Assign server to firewall

### [Inference](docs/sdks/inference/README.md)

* [GetInferenceModels](docs/sdks/inference/README.md#getinferencemodels) - List available inference models
* [GetInferenceAPIKeys](docs/sdks/inference/README.md#getinferenceapikeys) - List inference API keys
* [PostInferenceAPIKey](docs/sdks/inference/README.md#postinferenceapikey) - Create an inference API key
* [DeleteInferenceAPIKey](docs/sdks/inference/README.md#deleteinferenceapikey) - Revoke an inference API key
* [GetInferenceUsage](docs/sdks/inference/README.md#getinferenceusage) - Get inference usage for a project
* [GetInferenceEndpoints](docs/sdks/inference/README.md#getinferenceendpoints) - List dedicated inference endpoints
* [PostInferenceEndpoint](docs/sdks/inference/README.md#postinferenceendpoint) - Order a dedicated inference endpoint
* [GetInferenceEndpoint](docs/sdks/inference/README.md#getinferenceendpoint) - Retrieve a dedicated inference endpoint
* [DeleteInferenceEndpoint](docs/sdks/inference/README.md#deleteinferenceendpoint) - Delete a dedicated inference endpoint
* [PatchInferenceEndpoint](docs/sdks/inference/README.md#patchinferenceendpoint) - Scale a dedicated inference endpoint

### [IpAddresses](docs/sdks/ipaddresses/README.md)

* [List](docs/sdks/ipaddresses/README.md#list) - List IPs
* [Get](docs/sdks/ipaddresses/README.md#get) - Retrieve an IP

### [~~KubernetesClusters~~](docs/sdks/kubernetesclusters/README.md)

* [~~ListKubernetesClusters~~](docs/sdks/kubernetesclusters/README.md#listkubernetesclusters) - List Kubernetes Clusters :warning: **Deprecated**
* [~~CreateKubernetesCluster~~](docs/sdks/kubernetesclusters/README.md#createkubernetescluster) - Create a Kubernetes Cluster :warning: **Deprecated**
* [~~ListKubernetesAvailableVersions~~](docs/sdks/kubernetesclusters/README.md#listkubernetesavailableversions) - List Available Kubernetes Versions :warning: **Deprecated**
* [~~GetKubernetesCluster~~](docs/sdks/kubernetesclusters/README.md#getkubernetescluster) - Get a Kubernetes Cluster :warning: **Deprecated**
* [~~DeleteKubernetesCluster~~](docs/sdks/kubernetesclusters/README.md#deletekubernetescluster) - Delete a Kubernetes Cluster :warning: **Deprecated**
* [~~UpdateKubernetesCluster~~](docs/sdks/kubernetesclusters/README.md#updatekubernetescluster) - Update Kubernetes Cluster :warning: **Deprecated**
* [~~GetKubernetesClusterKubeconfig~~](docs/sdks/kubernetesclusters/README.md#getkubernetesclusterkubeconfig) - Get Kubernetes Cluster Kubeconfig :warning: **Deprecated**

### [Lks](docs/sdks/lks/README.md)

* [ListLksClusters](docs/sdks/lks/README.md#listlksclusters) - List LKS clusters
* [CreateLksCluster](docs/sdks/lks/README.md#createlkscluster) - Create an LKS cluster
* [GetLksCluster](docs/sdks/lks/README.md#getlkscluster) - Get an LKS cluster
* [DeleteLksCluster](docs/sdks/lks/README.md#deletelkscluster) - Delete an LKS cluster
* [UpdateLksCluster](docs/sdks/lks/README.md#updatelkscluster) - Update an LKS cluster
* [GetLksClusterKubeconfig](docs/sdks/lks/README.md#getlksclusterkubeconfig) - Get the cluster kubeconfig
* [ListLksNodePools](docs/sdks/lks/README.md#listlksnodepools) - List node pools
* [CreateLksNodePool](docs/sdks/lks/README.md#createlksnodepool) - Create a node pool
* [GetLksNodePool](docs/sdks/lks/README.md#getlksnodepool) - Get a node pool
* [DeleteLksNodePool](docs/sdks/lks/README.md#deletelksnodepool) - Delete a node pool
* [UpdateLksNodePool](docs/sdks/lks/README.md#updatelksnodepool) - Update a node pool
* [ListLksNodes](docs/sdks/lks/README.md#listlksnodes) - List nodes
* [ListLksAvailableVersions](docs/sdks/lks/README.md#listlksavailableversions) - List available Kubernetes versions
* [ListLksSites](docs/sdks/lks/README.md#listlkssites) - List sites available for LKS
* [ListLksAllocatableServers](docs/sdks/lks/README.md#listlksallocatableservers) - List servers that can join an allocated node pool

### [ManagedDatabases](docs/sdks/manageddatabases/README.md)

* [ShowManagedDatabaseMetrics](docs/sdks/manageddatabases/README.md#showmanageddatabasemetrics) - Show managed database metrics
* [ListManagedDatabases](docs/sdks/manageddatabases/README.md#listmanageddatabases) - List managed databases
* [~~CreateManagedDatabase~~](docs/sdks/manageddatabases/README.md#createmanageddatabase) - Create a managed database :warning: **Deprecated**
* [ShowManagedDatabase](docs/sdks/manageddatabases/README.md#showmanageddatabase) - Show a managed database
* [DestroyManagedDatabase](docs/sdks/manageddatabases/README.md#destroymanageddatabase) - Destroy a managed database
* [UpdateManagedDatabase](docs/sdks/manageddatabases/README.md#updatemanageddatabase) - Update a managed database
* [ListManagedDatabaseBackups](docs/sdks/manageddatabases/README.md#listmanageddatabasebackups) - List managed database backups

### [MarketplaceApps](docs/sdks/marketplaceapps/README.md)

* [ListMarketplaceApps](docs/sdks/marketplaceapps/README.md#listmarketplaceapps) - List marketplace apps
* [GetMarketplaceApp](docs/sdks/marketplaceapps/README.md#getmarketplaceapp) - Retrieve a marketplace app

### [ObjectStorage](docs/sdks/objectstorage/README.md)

* [GetStorageUsage](docs/sdks/objectstorage/README.md#getstorageusage) - List storage usage
* [GetStorageAccessKeys](docs/sdks/objectstorage/README.md#getstorageaccesskeys) - List access keys
* [PostStorageAccessKeys](docs/sdks/objectstorage/README.md#poststorageaccesskeys) - Create access key
* [DeleteStorageAccessKeysUsername](docs/sdks/objectstorage/README.md#deletestorageaccesskeysusername) - Delete access key
* [GetStorageBucketAccessKeys](docs/sdks/objectstorage/README.md#getstoragebucketaccesskeys) - List bucket access keys
* [GetStorageBuckets](docs/sdks/objectstorage/README.md#getstoragebuckets) - List buckets
* [PostStorageBuckets](docs/sdks/objectstorage/README.md#poststoragebuckets) - Create bucket
* [GetStorageBucket](docs/sdks/objectstorage/README.md#getstoragebucket) - Retrieve bucket
* [DeleteStorageBuckets](docs/sdks/objectstorage/README.md#deletestoragebuckets) - Delete bucket
* [PatchStorageBuckets](docs/sdks/objectstorage/README.md#patchstoragebuckets) - Update bucket
* [GetStorageBucketLifecycleRules](docs/sdks/objectstorage/README.md#getstoragebucketlifecyclerules) - List lifecycle rules
* [PostStorageBucketLifecycleRules](docs/sdks/objectstorage/README.md#poststoragebucketlifecyclerules) - Create lifecycle rule
* [GetStorageBucketLifecycleRule](docs/sdks/objectstorage/README.md#getstoragebucketlifecyclerule) - Retrieve lifecycle rule
* [DeleteStorageBucketLifecycleRule](docs/sdks/objectstorage/README.md#deletestoragebucketlifecyclerule) - Delete lifecycle rule
* [PatchStorageBucketLifecycleRule](docs/sdks/objectstorage/README.md#patchstoragebucketlifecyclerule) - Update lifecycle rule
* [GetStorageBucketMetrics](docs/sdks/objectstorage/README.md#getstoragebucketmetrics) - Retrieve bucket metrics

### [OperatingSystems](docs/sdks/operatingsystems/README.md)

* [ListPlans](docs/sdks/operatingsystems/README.md#listplans) - List operating systems

### [Plans](docs/sdks/plans/README.md)

* [List](docs/sdks/plans/README.md#list) - List plans
* [Get](docs/sdks/plans/README.md#get) - Retrieve plan
* [GetBandwidth](docs/sdks/plans/README.md#getbandwidth) - List bandwidth plans
* [UpdateBandwidth](docs/sdks/plans/README.md#updatebandwidth) - Update bandwidth packages
* [ListStorage](docs/sdks/plans/README.md#liststorage) - List storage plans
* [GetLksPlans](docs/sdks/plans/README.md#getlksplans) - List LKS plans
* [GetManagedDatabasePlans](docs/sdks/plans/README.md#getmanageddatabaseplans) - List managed database plans

### [Plans.Vm](docs/sdks/vm/README.md)

* [List](docs/sdks/vm/README.md#list) - List VM plans

### [PrivateNetworks](docs/sdks/privatenetworks/README.md)

* [List](docs/sdks/privatenetworks/README.md#list) - List VLANs
* [Create](docs/sdks/privatenetworks/README.md#create) - Create VLAN
* [Update](docs/sdks/privatenetworks/README.md#update) - Update VLAN
* [Get](docs/sdks/privatenetworks/README.md#get) - Retrieve VLAN
* [ListAssignments](docs/sdks/privatenetworks/README.md#listassignments) - List VLAN assignments
* [Assign](docs/sdks/privatenetworks/README.md#assign) - Assign VLAN
* [DeleteAssignment](docs/sdks/privatenetworks/README.md#deleteassignment) - Delete VLAN assignment

### [Projects](docs/sdks/projects/README.md)

* [List](docs/sdks/projects/README.md#list) - List projects
* [Create](docs/sdks/projects/README.md#create) - Create project
* [Update](docs/sdks/projects/README.md#update) - Update project
* [Delete](docs/sdks/projects/README.md#delete) - Delete project
* [GetProject](docs/sdks/projects/README.md#getproject) - Retrieve project

### [~~Projects.SshKeys~~](docs/sdks/latitudeshprojectssshkeys/README.md)

* [~~PostProjectSSHKey~~](docs/sdks/latitudeshprojectssshkeys/README.md#postprojectsshkey) - Create SSH Key :warning: **Deprecated**

### [PublicNetworks](docs/sdks/publicnetworks/README.md)

* [GetPublicNetworks](docs/sdks/publicnetworks/README.md#getpublicnetworks) - List networks
* [CreatePublicNetwork](docs/sdks/publicnetworks/README.md#createpublicnetwork) - Create a network
* [GetPublicNetwork](docs/sdks/publicnetworks/README.md#getpublicnetwork) - Retrieve a network
* [DestroyPublicNetwork](docs/sdks/publicnetworks/README.md#destroypublicnetwork) - Delete a network
* [UpdatePublicNetworkIP](docs/sdks/publicnetworks/README.md#updatepublicnetworkip) - Update a network IP

### [Regions](docs/sdks/regions/README.md)

* [Get](docs/sdks/regions/README.md#get) - List regions
* [Fetch](docs/sdks/regions/README.md#fetch) - Retrieve region

### [Roles](docs/sdks/roles/README.md)

* [List](docs/sdks/roles/README.md#list) - List roles
* [Get](docs/sdks/roles/README.md#get) - Retrieve role

### [SandboxesPreview](docs/sdks/sandboxespreview/README.md)

* [GetSandboxes](docs/sdks/sandboxespreview/README.md#getsandboxes) - List sandboxes
* [CreateSandbox](docs/sdks/sandboxespreview/README.md#createsandbox) - Create sandbox
* [GetSandbox](docs/sdks/sandboxespreview/README.md#getsandbox) - Retrieve sandbox
* [DestroySandbox](docs/sdks/sandboxespreview/README.md#destroysandbox) - Delete sandbox
* [ExecSandbox](docs/sdks/sandboxespreview/README.md#execsandbox) - Run a command in a sandbox

### [Servers](docs/sdks/servers/README.md)

* [List](docs/sdks/servers/README.md#list) - List servers
* [Create](docs/sdks/servers/README.md#create) - Create server
* [Get](docs/sdks/servers/README.md#get) - Retrieve server
* [Update](docs/sdks/servers/README.md#update) - Update server
* [Delete](docs/sdks/servers/README.md#delete) - Remove server
* [GetDeployConfig](docs/sdks/servers/README.md#getdeployconfig) - Retrieve deploy config
* [UpdateDeployConfig](docs/sdks/servers/README.md#updatedeployconfig) - Update deploy config
* [Lock](docs/sdks/servers/README.md#lock) - Lock server
* [Unlock](docs/sdks/servers/README.md#unlock) - Unlock server
* [StartOutOfBandConnection](docs/sdks/servers/README.md#startoutofbandconnection) - Create out-of-band connection
* [GetOutOfBand](docs/sdks/servers/README.md#getoutofband) - List out-of-band connections
* [RunAction](docs/sdks/servers/README.md#runaction) - Run power action
* [CreateIpmiSession](docs/sdks/servers/README.md#createipmisession) - Create IPMI credentials
* [StartRescueMode](docs/sdks/servers/README.md#startrescuemode) - Put server in rescue mode
* [ExitRescueMode](docs/sdks/servers/README.md#exitrescuemode) - Exits rescue mode
* [ScheduleDeletion](docs/sdks/servers/README.md#scheduledeletion) - Schedule server deletion
* [UnscheduleDeletion](docs/sdks/servers/README.md#unscheduledeletion) - Unschedule server deletion
* [Reinstall](docs/sdks/servers/README.md#reinstall) - Run Server Reinstall

### [SSHKeys](docs/sdks/sshkeys/README.md)

* [~~List~~](docs/sdks/sshkeys/README.md#list) - List SSH Keys :warning: **Deprecated**
* [~~Get~~](docs/sdks/sshkeys/README.md#get) - Retrieve Project SSH Key :warning: **Deprecated**
* [~~ModifyProjectKey~~](docs/sdks/sshkeys/README.md#modifyprojectkey) - Update Project SSH Key :warning: **Deprecated**
* [~~RemoveFromProject~~](docs/sdks/sshkeys/README.md#removefromproject) - Delete Project SSH Key :warning: **Deprecated**
* [ListAll](docs/sdks/sshkeys/README.md#listall) - List SSH Keys
* [Create](docs/sdks/sshkeys/README.md#create) - Create SSH Key
* [Retrieve](docs/sdks/sshkeys/README.md#retrieve) - Retrieve SSH Key
* [Update](docs/sdks/sshkeys/README.md#update) - Update SSH Key
* [Delete](docs/sdks/sshkeys/README.md#delete) - Delete SSH Key

### [Tags](docs/sdks/tags/README.md)

* [List](docs/sdks/tags/README.md#list) - List tags
* [Create](docs/sdks/tags/README.md#create) - Create tag
* [Update](docs/sdks/tags/README.md#update) - Update tag
* [Delete](docs/sdks/tags/README.md#delete) - Delete tag

### [TeamMembers](docs/sdks/teammembers/README.md)

* [PostTeamMembers](docs/sdks/teammembers/README.md#postteammembers) - Create member
* [Delete](docs/sdks/teammembers/README.md#delete) - Remove a member

### [Teams](docs/sdks/teams/README.md)

* [Get](docs/sdks/teams/README.md#get) - Retrieve team
* [Create](docs/sdks/teams/README.md#create) - Create team
* [Update](docs/sdks/teams/README.md#update) - Update team

#### [Teams.Members](docs/sdks/members/README.md)

* [GetTeamMembers](docs/sdks/members/README.md#getteammembers) - List members

### [Traffic](docs/sdks/traffic/README.md)

* [Get](docs/sdks/traffic/README.md#get) - Retrieve traffic
* [GetQuota](docs/sdks/traffic/README.md#getquota) - Retrieve traffic quota

### [UserData](docs/sdks/userdata/README.md)

* [~~GetProjectUsersData~~](docs/sdks/userdata/README.md#getprojectusersdata) - List Project user data :warning: **Deprecated**
* [~~GetProjectUserData~~](docs/sdks/userdata/README.md#getprojectuserdata) - Retrieve Project user data :warning: **Deprecated**
* [~~DeleteProjectUserData~~](docs/sdks/userdata/README.md#deleteprojectuserdata) - Delete Project user data :warning: **Deprecated**
* [~~Create~~](docs/sdks/userdata/README.md#create) - Create Project user data :warning: **Deprecated**
* [~~UpdateForProject~~](docs/sdks/userdata/README.md#updateforproject) - Update Project user data :warning: **Deprecated**
* [List](docs/sdks/userdata/README.md#list) - List user data
* [CreateNew](docs/sdks/userdata/README.md#createnew) - Create user data
* [Retrieve](docs/sdks/userdata/README.md#retrieve) - Retrieve user data
* [Update](docs/sdks/userdata/README.md#update) - Update user data
* [Delete](docs/sdks/userdata/README.md#delete) - Delete user data

### [UserProfile](docs/sdks/userprofile/README.md)

* [Get](docs/sdks/userprofile/README.md#get) - Retrieve profile
* [Update](docs/sdks/userprofile/README.md#update) - Update profile
* [ListTeams](docs/sdks/userprofile/README.md#listteams) - List user teams

### [VirtualMachineBackups](docs/sdks/virtualmachinebackups/README.md)

* [ListForVirtualMachine](docs/sdks/virtualmachinebackups/README.md#listforvirtualmachine) - List a VM's backups
* [CreateForVirtualMachine](docs/sdks/virtualmachinebackups/README.md#createforvirtualmachine) - Create VM backup
* [List](docs/sdks/virtualmachinebackups/README.md#list) - List all VM backups
* [Create](docs/sdks/virtualmachinebackups/README.md#create) - Create VM backup (top-level)
* [Get](docs/sdks/virtualmachinebackups/README.md#get) - Get VM backup
* [Delete](docs/sdks/virtualmachinebackups/README.md#delete) - Delete VM backup

### [VirtualMachineRestores](docs/sdks/virtualmachinerestores/README.md)

* [ListForVirtualMachineBackup](docs/sdks/virtualmachinerestores/README.md#listforvirtualmachinebackup) - List a backup's restores
* [CreateForVirtualMachineBackup](docs/sdks/virtualmachinerestores/README.md#createforvirtualmachinebackup) - Create VM restore
* [ListForBackup](docs/sdks/virtualmachinerestores/README.md#listforbackup) - List a backup's restores (top-level backup path)
* [List](docs/sdks/virtualmachinerestores/README.md#list) - List all VM restores
* [Create](docs/sdks/virtualmachinerestores/README.md#create) - Create VM restore (flat)
* [Get](docs/sdks/virtualmachinerestores/README.md#get) - Get VM restore

### [VirtualMachines](docs/sdks/virtualmachines/README.md)

* [Create](docs/sdks/virtualmachines/README.md#create) - Create VM
* [List](docs/sdks/virtualmachines/README.md#list) - List VMs
* [Get](docs/sdks/virtualmachines/README.md#get) - Retrieve VM
* [Delete](docs/sdks/virtualmachines/README.md#delete) - Destroy VM
* [UpdateVirtualMachine](docs/sdks/virtualmachines/README.md#updatevirtualmachine) - Update VM
* [CreateVirtualMachineAction](docs/sdks/virtualmachines/README.md#createvirtualmachineaction) - Run VM power action
* [ShowVirtualMachineMetrics](docs/sdks/virtualmachines/README.md#showvirtualmachinemetrics) - Retrieve VM metrics
* [ListVirtualMachineNetworkAttachments](docs/sdks/virtualmachines/README.md#listvirtualmachinenetworkattachments) - List VM network attachments
* [CreateVirtualMachineNetworkAttachment](docs/sdks/virtualmachines/README.md#createvirtualmachinenetworkattachment) - Attach a network to a VM
* [DestroyVirtualMachineNetworkAttachment](docs/sdks/virtualmachines/README.md#destroyvirtualmachinenetworkattachment) - Detach a network from a VM
* [LockVirtualMachine](docs/sdks/virtualmachines/README.md#lockvirtualmachine) - Lock virtual machine
* [UnlockVirtualMachine](docs/sdks/virtualmachines/README.md#unlockvirtualmachine) - Unlock virtual machine

### [VirtualNetworks](docs/sdks/virtualnetworks/README.md)

* [Delete](docs/sdks/virtualnetworks/README.md#delete) - Delete VLAN

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Pagination [pagination] -->
## Pagination

Some of the endpoints in this SDK support pagination. To use pagination, you make your SDK calls as usual, but the
returned response object will have a `Next` method that can be called to pull down the next group of results. If the
return value of `Next` is `nil`, then there are no more pages to be fetched.

Here's an example of one such pagination call:
```go
package main

import (
	"context"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"log"
	"os"
)

func main() {
	ctx := context.Background()

	s := latitudeshgosdk.New(
		latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
	)

	res, err := s.Inference.GetInferenceEndpoints(ctx, "proj_vYAZqG3pqMQ94", latitudeshgosdk.Pointer[int64](50), latitudeshgosdk.Pointer[int64](1), nil)
	if err != nil {
		log.Fatal(err)
	}
	if res.InferenceEndpoints != nil {
		for {
			// handle items

			res, err = res.Next()

			if err != nil {
				// handle error
			}

			if res == nil {
				break
			}
		}
	}
}

```
<!-- End Pagination [pagination] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries. If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API. However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a `retry.Config` object to the call by using the `WithRetries` option:
```go
package main

import (
	"context"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/retry"
	"log"
	"models/operations"
	"os"
)

func main() {
	ctx := context.Background()

	s := latitudeshgosdk.New(
		latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
	)

	res, err := s.APIKeys.List(ctx, operations.WithRetries(
		retry.Config{
			Strategy: "backoff",
			Backoff: &retry.BackoffStrategy{
				InitialInterval: 1,
				MaxInterval:     50,
				Exponent:        1.1,
				MaxElapsedTime:  100,
			},
			RetryConnectionErrors: false,
		}))
	if err != nil {
		log.Fatal(err)
	}
	if res.APIKeys != nil {
		// handle response
	}
}

```

If you'd like to override the default retry strategy for all operations that support retries, you can use the `WithRetryConfig` option at SDK initialization:
```go
package main

import (
	"context"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/retry"
	"log"
	"os"
)

func main() {
	ctx := context.Background()

	s := latitudeshgosdk.New(
		latitudeshgosdk.WithRetryConfig(
			retry.Config{
				Strategy: "backoff",
				Backoff: &retry.BackoffStrategy{
					InitialInterval: 1,
					MaxInterval:     50,
					Exponent:        1.1,
					MaxElapsedTime:  100,
				},
				RetryConnectionErrors: false,
			}),
		latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
	)

	res, err := s.APIKeys.List(ctx)
	if err != nil {
		log.Fatal(err)
	}
	if res.APIKeys != nil {
		// handle response
	}
}

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

Handling errors in this SDK should largely match your expectations. All operations return a response object or an error, they will never return both.

By Default, an API error will return `components.APIError`. When custom error responses are specified for an operation, the SDK may also return their associated error. You can refer to respective *Errors* tables in SDK docs for more details on possible error types for each operation.

For example, the `GetInferenceModels` function may return the following errors:

| Error Type             | Status Code   | Content Type             |
| ---------------------- | ------------- | ------------------------ |
| components.ErrorObject | 401, 403, 404 | application/vnd.api+json |
| components.ErrorObject | 503           | application/vnd.api+json |
| components.APIError    | 4XX, 5XX      | \*/\*                    |

### Example

```go
package main

import (
	"context"
	"errors"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"github.com/latitudesh/latitudesh-go-sdk/models/components"
	"log"
	"os"
)

func main() {
	ctx := context.Background()

	s := latitudeshgosdk.New(
		latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
	)

	res, err := s.Inference.GetInferenceModels(ctx, "proj_AoW6vRnwkvLn0")
	if err != nil {

		var e *components.ErrorObject
		if errors.As(err, &e) {
			// handle error
			log.Fatal(e.Error())
		}

		var e *components.ErrorObject
		if errors.As(err, &e) {
			// handle error
			log.Fatal(e.Error())
		}

		var e *components.APIError
		if errors.As(err, &e) {
			// handle error
			log.Fatal(e.Error())
		}
	}
}

```
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Index

You can override the default server globally using the `WithServerIndex(serverIndex int)` option when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the indexes associated with the available servers:

| #   | Server                    | Variables          | Description |
| --- | ------------------------- | ------------------ | ----------- |
| 0   | `https://api.latitude.sh` | `latitude_api_key` |             |
| 1   | `http://api.latitude.sh`  | `latitude_api_key` |             |

If the selected server has variables, you may override its default values using the associated option(s):

| Variable           | Option                                      | Default                        | Description |
| ------------------ | ------------------------------------------- | ------------------------------ | ----------- |
| `latitude_api_key` | `WithLatitudeAPIKey(latitudeAPIKey string)` | `"<insert your api key here>"` |             |

#### Example

```go
package main

import (
	"context"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"log"
	"os"
)

func main() {
	ctx := context.Background()

	s := latitudeshgosdk.New(
		latitudeshgosdk.WithServerIndex(0),
		latitudeshgosdk.WithLatitudeAPIKey("<insert your api key here>"),
		latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
	)

	res, err := s.APIKeys.List(ctx)
	if err != nil {
		log.Fatal(err)
	}
	if res.APIKeys != nil {
		// handle response
	}
}

```

### Override Server URL Per-Client

The default server can also be overridden globally using the `WithServerURL(serverURL string)` option when initializing the SDK client instance. For example:
```go
package main

import (
	"context"
	latitudeshgosdk "github.com/latitudesh/latitudesh-go-sdk"
	"log"
	"os"
)

func main() {
	ctx := context.Background()

	s := latitudeshgosdk.New(
		latitudeshgosdk.WithServerURL("http://api.latitude.sh"),
		latitudeshgosdk.WithSecurity(os.Getenv("LATITUDESH_BEARER")),
	)

	res, err := s.APIKeys.List(ctx)
	if err != nil {
		log.Fatal(err)
	}
	if res.APIKeys != nil {
		// handle response
	}
}

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The Go SDK makes API calls that wrap an internal HTTP client. The requirements for the HTTP client are very simple. It must match this interface:

```go
type HTTPClient interface {
	Do(req *http.Request) (*http.Response, error)
}
```

The built-in `net/http` client satisfies this interface and a default client based on the built-in is provided by default. To replace this default with a client of your own, you can implement this interface yourself or provide your own client configured as desired. Here's a simple example, which adds a client with a 30 second timeout.

```go
import (
	"net/http"
	"time"

	"github.com/latitudesh/latitudesh-go-sdk"
)

var (
	httpClient = &http.Client{Timeout: 30 * time.Second}
	sdkClient  = latitudeshgosdk.New(latitudeshgosdk.WithClient(httpClient))
)
```

This can be a convenient way to configure timeouts, cookies, proxies, custom headers, and other low-level configuration.
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Special Types [types] -->
## Special Types

This SDK defines the following custom types to assist with marshalling and unmarshalling data.

### Date

`types.Date` is a wrapper around time.Time that allows for JSON marshaling a date string formatted as "2006-01-02".

#### Usage

```go
d1 := types.NewDate(time.Now()) // returns *types.Date

d2 := types.DateFromTime(time.Now()) // returns types.Date

d3, err := types.NewDateFromString("2019-01-01") // returns *types.Date, error

d4, err := types.DateFromString("2019-01-01") // returns types.Date, error

d5 := types.MustNewDateFromString("2019-01-01") // returns *types.Date and panics on error

d6 := types.MustDateFromString("2019-01-01") // returns types.Date and panics on error
```
<!-- End Special Types [types] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->
