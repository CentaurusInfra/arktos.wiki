# Goals
## Top priority
1. VM support
1. Mizar integration
1. Daemonset, system pod support
1. Cluster initialization tool

## Secondary priority and backlog
1. Scalabity
1. Adopt service support automation into Kubemark
1. PVC support - PR 977
1. Management plane resource optimization - thoughts

# Current status
## Release 0.9
1. 1TP/1RP 25K cluster p99 ~ 5s with system throughput 100/25
1. 2TP/2RP 50K cluster p99 7.32s with system throughput 200/50
1. 5TP/5RP 50K cluster p99 3.7s with system throughput 200/50

## Current Work in Progress (2/1)
1. VM support
    * Arktos API extension to support OpenStack-like REST APIsto CREATE/GET/LIST/OPERATIONs on VMs - Yunwen
      * <del>Design doc ([PR 1226](https://github.com/CentaurusInfra/arktos/pull/1226)) - done</del>

     |Time        |Description|
     |------------|-----------|
     |<del>12/15/2021</del>  | <del>Support single VM creation/list/get/delete, with default network, image and flavor [PR 1242](https://github.com/CentaurusInfra/arktos/pull/1242)</del>|
     |<del>1/6/2022</del> | <del>Support vm actions <br> Regression in VM action operations in Arktos [Issue 1251](https://github.com/CentaurusInfra/arktos/issues/1251)</del> |
     |1/4/2022 | <del>Add static image registry and flavor route and config map for basic images, and basic Openstack flavors </b><br><del>[PR 1249](https://github.com/CentaurusInfra/arktos/pull/1249), [PR 1267](https://github.com/CentaurusInfra/arktos/pull/1267)</del>|
     |1/21/2022  | <del>Support create VMs in batch with deployment/replicaset<br>  - <del>batch creation with replicaset [PR 1284](https://github.com/CentaurusInfra/arktos/pull/1284)</del>|
     |1/24/2022 -| buffer |

      * <b>Priority of tasks for the next 1-2 weeks.</b>
           * <del>Bar for merging master, essential UT cases. PR 1331</del>
           * <b>Arktos-up.sh use Mizar for VM network. hopefully this is just a verification effort after mizar+arktos integration, with minor modification of the VM request structure. Pending fix and verification on Mizar issue: # and Arktos issue #1324</b>
           * Get a test VM for other team to try out, OR instruction on how to set the env up and running the test scripts. Done with Ubuntu 18.04. Pending fix of issue #1324 for OS 20.04
           * <del>Design doc update -- TODOs to make it an official Arktos API extension to support OpenStack NOVA-like-API calls. PR 1341</del>
           * <del>Punt.  Batch deletion option for not re-creating VM after being deleted -- likely punt for post 130</del>

    * Kubemark(perf/scale)test automation with VM types
      * test infra changes
      * baseline of perf data with VM types
    * Arktos VM runtime design optimization(design and POC)
      * runtime to eliminate the Podsandbox for VM types
      * podConvertor to directly convert VM to libvirt xml VM format
      * I/O optimization for VM type
      * network optimization for VM type

1. <b>Cluster initialization tool</b>
    * <del>Kube up support scale out - ([PR 1227](https://github.com/CentaurusInfra/arktos/pull/1227))</del>
    * <b>Kube up admin cluster support ubuntu 20.04 and scale out</b>
        * <del>Replace docker with containerd in kube up - Sonya</del>
        * <del>Daemonset support in kube up scale out - Hongwei</del>
        * <del>Node ready investigation [PR 1292](https://github.com/CentaurusInfra/arktos/pull/1292) Hongwei</del>
        * <del>Create default network object for system tenant upon cluster start up - Carl [Issue 1279](https://github.com/CentaurusInfra/arktos/issues/1279) [PR 1310](https://github.com/CentaurusInfra/arktos/pull/1310)</del>
        * <del>Start arktos network controller - Sonya [RP 1298](https://github.com/CentaurusInfra/arktos/pull/1298)</del>
        * 500 node perf test with scale up & scale out (2x2) - 1/12, 1/27 working
        * <del>Confirm kube up scale up with host network for management plane pods, flannel for customer pods, Ubuntu 20.04 - On hold</del>
    * Kube up optimization
1. Mizar integration - Hongwei, Carl, Ying H.
    * Mizar test/release process update request - Vinay [Issue 595](https://github.com/CentaurusInfra/mizar/issues/595)
    * Mizar integration with Arktos scale up - Hong, Vinay, YingH.
        * <del>Case 1: VPC0 creation - POC ready 11/12, Mizar code has issue after gPRC code merge</del>
            * <del>PR 1114 not stable (1/4 works) - Hong Chang's change works 11/11</del>
            * <del>Stabilize Arktos integration with Mizar - ([RP 1223](https://github.com/CentaurusInfra/arktos/pull/1223)) 11/12</del>
        * <del>Case 1.5: Create second VPC in system tenant default namespace, attach pod to the new VPC - assigned IP from vpc0 - ([Issue 567](https://github.com/CentaurusInfra/mizar/issues/567)) - Closed as this case works following new [Mizar manual](https://github.com/CentaurusInfra/mizar/blob/dev-next/docs/design/mp_pod_to_vpc_subnet.md)</del>
            * <del>Previous configuration via arkto network object stopped working, Mizar plan to decouple with Arktos, does not have plan to maintain it</del>
            * <del>Pod created in system tenant can be attached to secondary VPC successfully</del>
        * <del>Case 2: Create VPC for new tenant [Issue 568](https://github.com/CentaurusInfra/mizar/issues/568)</del>
            * <del>Pod in non system tenant cannot be attached to VPC created in system tenant</del>
            * <del>Tenant pod was correct annotation with new VPC, but got ip in default VPC</del>
                * <del>Mizar currently uses Annotation for K8s and Label for Arktos. Mizar will make changes to use Annotation only.</del>
        * <b>Case 3: Multi-tenant network isolation - verify - YingH</b>
        * <del>Case 4: Add minion, validate pod created in system tenant with VPC0 can communicate with pod created in master</del>
            * <del>Not working with kubeadm set up cluster ([Issue 562](https://github.com/CentaurusInfra/mizar/issues/562))</del>
                * <del>Started master with Mizar enabled, started worker with Mizar enabled, node is ready (via 8080), netpods are running. Pods deployed on master node can ping each other on the same node, cannot ping other pods on worker. Pods deployed on worker node cannot ping others. - Hong fixed it 12/2</del>
            * <del>Vinay said set up cluster and join worker then start Mizar should work, will check the new steps in Arkto. If it works, 562 won't be a blocking issue - 11/30 update on issue 562 tells us this steps should not work as well.</del>
            * <del>Pod created in worker cannot ping others - Hong</del>
        * <del>Case 5: deploy multiple pods via deployment</del>
            * <del>Each worker can only start 1-3 pods. Rest are pending network interface [Issue 578](https://github.com/CentaurusInfra/mizar/issues/578)</del>
    * <b>Mizar integration with Arktos scale out - YingH</b>, Carl
        * <del>1x1 with worker integrated with Mizar on dev env</del>
            * <del>Mizar node controller cannot get new worker node - [PR 1240](https://github.com/CentaurusInfra/arktos/pull/1240)</del>
        * <b>2x2 with Mizar on dev env</b>
            * <b>2x1 with Mizar w/o minion - Hong, YingH</b>
                * <del>Arktos bug: Incorrect env variable set up for multiple TPs [Issue 1253](https://github.com/CentaurusInfra/arktos/issues/1253) [PR 1257](https://github.com/CentaurusInfra/arktos/pull/1257)</del>
                * <del>Arkto bug: service support in multiple TP did not set FIRST_SERVICE_CLUSTER_IP for local dev env [PR 1259](https://github.com/CentaurusInfra/arktos/pull/1259)</del>
                * <del>Mizar: pod deployed from 2nd TP cannot ping other [PR 1263](https://github.com/CentaurusInfra/arktos/pull/1263)</del>
                * <del>Trying to start multiple pods, failed to start when there is more than one pod - Hong</del>
            * <del>2x1 with Mizar with minion </del>
                * <del>Support multiple TPs in worker start script [PR 1265](https://github.com/CentaurusInfra/arktos/pull/1265)</del>
            * <del>2x2 with Mizar w/o minion</del>
                * <del>Trying to start 2 netpod on tp1, only one started, 2nd failed to start with network issue (same as 2x1 w/o worker) </del>
            * <del>2x2 with Mizar with minion</del>
        * Dev env scale out support multiple minions - Carl
            * <del>Arktos up add minion with flannel in process mode</del>
            * Arktos scale out 1x1 add minions [PR 1230](https://github.com/CentaurusInfra/arktos/pull/1230) - on hold (Carl)
        * <del>KCM Mizar controller changes for multiple RP - YingH.</del>
    * <b>Tenant VPC support in Arktos-Mizar integration - Carl, YingH</b>
        * <del>Test create pod with VPC without arktos network object - Done </del>
        * <del>Multi-tenant support with Mizar-Arktos integration - Design - Hongwei, YingH [PR 1231](https://github.com/CentaurusInfra/arktos/pull/1231) </del>
        * <del>Arktos network controller cannot get event [PR 1237](https://github.com/CentaurusInfra/arktos/pull/1237)</del>
        * <del>Automatically create VPC and subnet for new tenant - Carl [PR 1281](https://github.com/CentaurusInfra/arktos/pull/1281)</del>
        * <b>Automatically assign pod ip from default tenant vpc - YingH</b><del>, Carl</del>
            * <b>Integration Test in local scale up env, with workers - YingH</b>
                * <del>Mizar does not release unused IP and stops after 32 ip addresses were used across the entire system - Hong</del>
                * <del>Tenant coredns-default pod stuck in ContainerCreating due to vpc annotation is missing [Issue 1293](https://github.com/CentaurusInfra/arktos/issues/1293) [PR 1295](https://github.com/CentaurusInfra/arktos/pull/1295) - YingH</del>
                * <del>Pod created with VPC annotation but force changed to default VPC [Issue 1285](https://github.com/CentaurusInfra/arktos/issues/1285) [PR 1296](https://github.com/CentaurusInfra/arktos/pull/1296) - YingH</del>
                * <del>When pod is scheduled to worker, it cannot be started correctly - missing proxy in worker - Ying H, pending [PR 1304](https://github.com/CentaurusInfra/arktos/pull/1304)</del>
                * Create a VPC/subnet manually, delete subnet/vpc stuck -P2 [Issue 1287](https://github.com/CentaurusInfra/arktos/issues/1287)
            * <b>Integration Test in local scale out env, with workers - YingH</b>
                * <b>2TP1RP with 1 worker, naturally deploy mizar operator - Hongwei </b>
                * <b>System Coredns, kube-dns are crashing and restarting in scale up and scale up env [1309](https://github.com/CentaurusInfra/arktos/issues/1309) - YingH</b>
        * <b>Automatically assign service ip from default tenant vpc - Ying, Phu</b>
    * Scalability design for Mizar controller - Hongwei, Carl, YingH, Phu, Vinay
        * Mizar network controller needs following information: tenant, pod, service, endpoint, node
        * Data volume is huge, check whether it can be minimized by getting partial objects - Phu
    * OS upgrade from Ubuntu 16.04 to 18.04/20.04 - Carl, Sonya
        * Mizar does not support 16.04. 1604 LTS end of life 4/2021
        * Arktos for dev need some changes to support 20.04 LTS
        * Kube up current depends on 16.04. Needs significant work - Upgrade to 20.04?
    * Kubemark(perf/scale) test automation with Mizar
1. <del>System pod support in scale out - YingH.</del>
    * <del>Kube proxy [PR 1250](https://github.com/CentaurusInfra/arktos/pull/1250)</del>
1. <del>Daemonset support in scale out - Hongwei</del>
    * <del>Manual set up daemonset in scale out: 1x1 - Hongwei ([Issue 1222](https://github.com/CentaurusInfra/arktos/issues/1222))</del>
        * <del>Add RP clients to daemonset controller - done [PR 1224](https://github.com/CentaurusInfra/arktos/pull/1224)</del>
    * <del>Review previous design, possibly combined with system pod support</del>
    * <del>Kubelet changes [PR 1244](https://github.com/CentaurusInfra/arktos/pull/1244)</del>
    * <del>Admin plugin - restrict to system tenant only [PR 1252](https://github.com/CentaurusInfra/arktos/pull/1252)</del>
1. Scalability
    * 60/75K - Sonya
         * <del>75K - 3TPx3RP QPS 100/25</del>
         * <del>60K - 3TPx3RP QPS 80/20?</del>
         * Premium network in GCE
    * <del>Scale up single cluster size 10/15K - Sonya - Done</del>
    * <del>Updated perf test tool running with K8s 1.18 - Sonya/Ying H.</del>
        * <del>K8s 1.18 code: https://github.com/Sindica/arktos/commits/release-1.18.5</del>
        * <del>Perf test code for 1.18: https://github.com/Sindica/perf-tests/tree/test-1.18.5-with-perftest-tools-lw-reduce</del>
        * <del>Before change, ```zgrep "\"verb\":\"list\"" kube-apiserver-audit.log* | grep pods | grep "\"userAgent\":\"clusterloader" | wc -l``` 997; after change, 8 (500 nodes density test 10/12).</del>
    * Watcher reduce impact experiment - Yunwen - on hold
    * API server throttling mechanism - Yunwen/Ying H. - on hold
1. Adopt service support automation into Kubemark - on hold

## Backlog
1. PV/PVC support - Ying H.
    * CSINodeInfo feature is disabled in scheduler (Issue 1099)
    * Underlying storage picking/support in GCP for release 1.0
1. TODO
    * Arktos network controller - integration with Mizar or KCM or adding Promethus monitoring
    * https://github.com/CentaurusInfra/arktos/issues/1192
    * Scheduler resource calculation correctness - post 1.0

# Note
1. Target release 1.0
1. Chinese New Year is Tuesday February 1st.  Considering time difference and weekend, the targeted latest release date will be Friday, January 28th, 2022.