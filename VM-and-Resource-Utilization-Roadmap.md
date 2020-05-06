# Roadmap

This section lists a brief overview of the release theme of each milestone, and the key features delivered by the milestone. 

The details of each milestone and the execution status are listed in the next section.  

| Milestone   |      Theme & Key Features |
|----------|-------------------|
| 430 | Initial scope support for Kubeedge
| 430 | Initial implementation of community approved Pod Vertical Scaling in Arktos
| 530 | Arktos runtime quality, Edge MEC requirement analysis
| 530 | Complete ResourceQuota, LimitRange support, and multiple container update ordering for Vertical Scaling
| 530 | Design doc of VM support of Vertical Scaling in Arktos
| 530 | Upstream implementation of Pod Vertical Scaling ready for community review for v1.19. 
| 630 | GPU and refined VM resource management, Bare metal support design
| 630 | Initial implementation of VM support for Vertical Scaling
| Post 630 | Bare metal support, research & collaboration
| Post 630 | VPA integration of Pod Vertical Scaling

# Details
## Milestone 04/30/2020
- [x] Run Arktos VM runtime in Kubeedge
- [ ] Initial implementation of community-approved Pod Vertical Scaling design in Arktos

## Milestone 05/30/2020
- [ ] Remove dependency of github.com in Arktos-up.sh [Issue 166](https://github.com/futurewei-cloud/arktos/issues/166)
- [ ] Unification of container and VM types under same cgroup parent [Issue 133](https://github.com/futurewei-cloud/arktos/issues/133)
- [ ] Code refactor in Arktos code base for VM runtime interfaces [Issue 84](https://github.com/futurewei-cloud/arktos/issues/84)
- [ ] Edge MEC VM runtime requirement analysis doc
- [ ] Add resize policy support for Pod Vertical Scaling.
- [ ] Add support for ResourceQuota, LimitRanger, and account for Pod-Overhead in Pod Vertical Scaling.
- [ ] Pod Vertical Scaling fault-tolerance against apiserver, scheduler, kubelet restarts.
- [ ] Concurrent requests (handle new requests when one is in progress)
- [ ] Design for VM support of Pod Vertical Scaling (CRI/VRI changes, investigate ballooning)

## Milestone 06/30/2020
- [ ] Add GPU end to end support for VM type  [Issue 264](https://github.com/futurewei-cloud/arktos/issues/264)
- [ ] Refined VM and container resource control and sharing  [Issue 266](https://github.com/futurewei-cloud/arktos/issues/266)
- [ ] Complete the VM snapshot feature support [Issue 269](https://github.com/futurewei-cloud/arktos/issues/269)
- [ ] Initial VM Pod Vertical Scaling implementation

## Post 06/30/2020
- [ ] Bare metal provision
- [ ] ARM Sanctuary PoC
- [ ] VPA integration for Pod Vertical Scaling feature



