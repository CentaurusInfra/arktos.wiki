# Infrastructure needs to be covered
1. Kube-up: scale out 2x2
1. Kube-up: scale out 1x1
1. Arktos up
1. Arktos up with 3 workers

# Test Success Standard
## Provisioning
1. Kubectl get bouncers, vpcs, subnets, dividers in provisioned status in reasonable time frame
   1. 2 min for VPC0?
   1. 30s for new tenant?

## IP assignment tolerance
1. If using docker.io/mizarnet/testpod:latest, no pre downloaded image, pod should start in < (1m?)
1. If using whoami or nginx image, pod should start in 2s

# Test cases
## Initial Provisioning
1. VPC0 creation automatically
1. Default system tenant VPC creation automatically
1. Create new tenant, has VPC provisioned successfully

## IP assignment for pod/services
The following test cases need to be do both in system tenant as well as in newly created tenant:
1. Pod created in system without Mizar annotation can be put into running state with IP range from default system tenant VPC as well tenant default VPC
1. Service created without Mizar annotation can have endpoint created with IP range from default tenant VPC<br>

## Test Connectivity
The following test cases need to be do both in system tenant as well as in newly created tenant:
1. Multiple pods sharing the same VPC can connect to each other - considering use different names for pods created in different tenant to ensure ping requests reached the correct pod
1. A pod that sharing the same VPC with a service can connect to the service

## Test Isolation
### VPC in same tenant
1. Pods not in the same VPC cannot connect to each other
1. Services not in the same VPC cannot connect to each other

### System vs. non system tenant
1. Pods not in same tenant cannot connect to each other
1. Services not in same tenant cannot connect to each other

### Two non system tenants
1. Pods not in same tenant cannot connect to each other
1. Services not in same tenant cannot connect to each other

## Initial test for performance
1. Create multiple pods (10, 100, 1000 (30 workers)) from a single deployment, whether all pods can be running. If so, how long it takes?
1. Create multiple tenants (1, 10, 100), how long it take to complete the initial provisioning

# Questions
1. Do we need to support VPC update in 130, i.e. switch from one VPC to another VPC within the same tenant (I don't think we need to support this case in 130. But remove mistakenly assigned VPC annotation should be able to put pod/service back to default VPC)

# Test Results
1. [mizar][kube-up][Scale-out][2TPx2RPx2worker] - Hongwei
* Create tenants
* Create ns
* Create pods/deployments/service
* Connect to pods/service
* Isolate
2. [mizar][local][Scale-out][2TPx2RPx2worker] - Carl
3. [default][local][Scale-up] - Carl
4. [default][kube-up][kubemark][scale-up][perf-test][500nodes] - Sonya
* PodStartupLatency < 3s; SaturationPodStartupLatency < 3s
* More details: https://github.com/CentaurusInfra/arktos/wiki/RELEASE-2022-0130-Perf-tests-Result
5. [default][kube-up][kubemark][scale-out][2TPx2RP][perf-test][500nodes] - Sonya
* PodStartupLatency < 3s; SaturationPodStartupLatency < 3s
* More details: https://github.com/CentaurusInfra/arktos/wiki/RELEASE-2022-0130-Perf-tests-Result

