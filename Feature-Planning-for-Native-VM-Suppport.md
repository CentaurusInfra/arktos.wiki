This document lists the features that we've done, and what's remaining for each feature area. A blank feature area means we haven't started it yet.

## VM Data Types
We have introduced v1.VirtualMachine as a built-in type, and also v1.CommonInfo for scheduling.

**Remaining Items:**

* More Fields in VmSpec, such as init data, console and vnc, etc.
* More fields in VMStatus, such as volume status, nic status, etc.
* Annotation or fields for other properties, like snapshot lists.
* Property validation, for example, do we allow 0.1 cpu core?

## Multiple CRI EndPoints
Currently Kubelet supports only one CRI endpoint. Since containers and VMs require different CRI servers, we need to support multiple CRI endpoints in Kubelet. The existing approaches, like having an external CRI Proxy, is not ideal because it hides the status of each individual runtime server, requires extra prefix on image names and extra setup and configuration cost.

**Remaining items:**

* Report the availability of individual CRI server as a part of node status
* Only schedule pods to the nodes that have required CRI servers.
* Do we still need Pod translation? Where should we split the VM/container execution flows inside Kubelet?

## CRI Interface Extension
As its name shows, the CRI interface is designed for container applications. VMs have more life-cycle changes or events to support, like reboot, taking snapshots, attaching a new nic, etc. We need to extend the interface.

**Remaining Items:**

* Do we want one interface or two interfaces?

## Full-function VM CRI Server
The current Virtlet CRI server only supports basic CRUD operations. We enhance it to build a full-function CRI server for VM.

**Remaining Items:**

* Is Image Translation still needed? If not remove it.
* Can Tap Manager be simplified? According to code comments it was due to a Golang bug. The bug should have been fixed now.
* Not start VM as root.
* What significant changes can we make to virtlet? Do we position it as a new CRI server or just an enhanced version of Virtlet?

## VM State Management
This feature is to support VM state transition operations: start, stop, and reboot. For a stopped VM, its computing resources should be released.

**Remaining items:**

* Do we need to support hibernate and resume?
* Do we need to introduce extra states (such as stopped) for pods?
* What actions will be disabled under certain pod states? For example, creating snapshots or restoring snapshots will fail if the VM is stopped.
* Do we support complex state transitions, like stopped -> active -> hibernate(if we support)?

## VM Configuration Management
This feature enables users to make configuration changes to VMs, whether running VMs or stopped VMs. Configurations include:

* Basic VM configurations, like CPU, memory
* network devices, volume devices, etc.

**Remaining items:**

* How to probe if a Runtime supports hot plug or not?

## VPC Networking
To integrate with VPC networking, we have extended the Pod definition to

**Remaining Items:**

* How to support service?
* Do we need to support stable IPs?

## Persistent Storage
We only added VolumeMount and VolumeDevice to the VMSpec. We didn't have enough resource to

**Remaining Items:**

* Finish end-to-end verification
* Volume configuration changes

## Cloud Init
## VNC & Console Support
## Live Migration
## Vertical Scaling
## GPU & SR-IOV Passthrough
## ARM Virtualization & Trust Zone