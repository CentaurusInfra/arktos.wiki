Welcome to the Arktos wiki! 

Below is a list of user documents and design documents that can help you quickly get familiar with Arktos. 

# Build and Setup

-   Onebox environment is easier to start with. See the "build Arktos" and "run Arktos" section in [Project Readme](https://github.com/centaurusinfra/arktos/blob/master/README.md) to setup your onebox environment.
-   If you want setup a multi-node Arktos cluster, refer to [this setup guide](https://github.com/centaurusinfra/arktos/blob/master/docs/setup-guide/multi-node-dev-cluster.md).
-   For data partitioned api server setup, refer to [this setup guide](https://github.com/centaurusinfra/arktos/blob/master/docs/setup-guide/arktos-apiserver-partition.md).

# Documents

Below are some overview, talks and design documents that will help you understand key features in Arktos.

-   Overview
    -   [Arktos Overview](https://docs.google.com/presentation/d/1PG1m27MYRh4kuq654W9HvdoZ5QDX9tWxoCMCfeOZUrE/edit?usp=sharing)
    -   [Arktos and Mizar](https://docs.google.com/presentation/d/10GLnNpi-tucwrq3DE022NwImHBhBxtDa1Nw6nA1dZ7I/edit?usp=sharing)

-   Scalability
    -   [Overall Scale out Architecture](https://github.com/CentaurusInfra/arktos/blob/master/docs/design-proposals/arch/arktos_scale_out.md)
    -   [Controller Framework Scale out](https://github.com/centaurusinfra/arktos/blob/master/docs/design-proposals/controller/scaleout-framework/ControllerFramework.md)
    -   [API Server Data Partition](https://github.com/centaurusinfra/arktos/blob/master/docs/design-proposals/apiserver/Data-Partition-Design.md)

-   Unified VM/Container
    -   [Common Abstract between VM and Container](https://github.com/centaurusinfra/arktos/blob/master/docs/design-proposals/apiserver/VM-Container-Common.md) 
    -   [Action APIs to support VM-specific lifecycle events](https://github.com/centaurusinfra/arktos/blob/master/docs/design-proposals/apiserver/Action-API-design.md)
    -   [Support for Multi Runtimes in Agent](https://github.com/centaurusinfra/arktos/blob/master/docs/design-proposals/node/Support-multiple-runtimes.md)
    -   [VPC support for VMs and Containers](https://github.com/centaurusinfra/arktos/blob/master/docs/design-proposals/network/NICAndVPCSupportInArktos.md) 

-   Multi-tenancy
    -   [Multi-Tenancy Design Overview](https://github.com/centaurusinfra/arktos/blob/master/docs/design-proposals/multi-tenancy/multi-tenancy-overview.md)
    -   [Multi-Tenancy API Resource Model](https://github.com/centaurusinfra/arktos/blob/master/docs/design-proposals/multi-tenancy/multi-tenancy-api-resource-model.md)
    -   [Multi-Tenancy Access Control](https://github.com/centaurusinfra/arktos/blob/master/docs/design-proposals/multi-tenancy/multi-tenancy-access-control.md)
    -   [Multi-Tenancy Scheduler and Controllers](https://github.com/centaurusinfra/arktos/blob/master/docs/design-proposals/multi-tenancy/multi-tenancy-schduler-agent-and-controllers.md)
    -   [Multi-Tenancy Networking](https://github.com/centaurusinfra/arktos/blob/master/docs/design-proposals/multi-tenancy/multi-tenancy-network.md)

-   For ML Workloads 
    -   [Features List](https://github.com/CentaurusInfra/arktos/blob/master/docs/misc/a_new_deep_learning_cluster_manager.pptx)
