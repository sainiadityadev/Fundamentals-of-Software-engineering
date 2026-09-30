# Virtualization and Containerization

Traditionally, a single machine runs only one OS.<br>
Installing a specific tool version(Java 11, NodeJs 20) commits the entire machine to that version.<br>
If you want different version, either install it on separate machine or uninstall/install version.<br>

Solution to this problem is to provide isolation, making a process or OS believe that it has exclusive access to hardware and resources.

![Virtualization and Containerization](images/vir_contain.png)

## Virtualization and Hypervisor
Virtualization allows to run multiple OS on a single machine, each with its own Kernel.(***Oracle VirtualBox, VMware***)<br>
Each guest OS or Virtual machine(VM) is a proper OS, with its own Kernel and tools.<br>
Each Virtual machine runs on a top of a Hypervisor.<br>

Hypervisor, a software sitting between multiple OS and physical hardware.<br>
It intercepts system calls made by each VM's kernel.
Each VM is assigned a dedicated slice of physical memory and CPU resources by the hypervisor at creation time.<br>
Within that slice, VM builds its own virtual memory mappings and behaves exactly as if it were installed on a new physical machine, it has no visibility into other VMs' memory or resources.

#### System call path
A process running on VM calls `accept()` system call,<br>
The VM's own Kernel receives that request and handles it as it normally would. It doesn't know it's inside a VM.<br>
VM's Kernel tries to talk to Hardware and it is intercepted by the Hypervisor.<br>
Hypervisor translate and forwards the request to Real Kernel(Host machine Kernel).<br>
Host Kernel executes and does actual work on hardware<br>
The answer travels back the same way: Host kernel → hypervisor → guest kernel → process.

#### Tradeoff with Virtualization
Each VM is heavy and resource intensive, as it has its own full OS and Kernel.<br>
Each VM requires booting a separate Kernel.
But VM offers a strong isolation boundaries, since each has its own Kernel, independent of other VM's Kernel.


## Containers
Virtual machine provides isolation, but most of the isolation benefit of a VM doesn't actually require duplicating the kernel.<br>
Instead of duplicating the kernel for every isolated environment, containers shares the host kernel and its features (namespaces and control groups) to create the illusion of isolation.<br>

### Namespace
A namespace is a kernel feature that scopes what a process can see and interact.<br>
namespaces are how the kernel achieves the "you can only see what I let you see" trick.
#### Mount namespace
Normally, a process can see all mounts the kernel exposes.<br>
Mount namespace creates an isolated view, a new directory is created on the host file system, and that directory is mounted as `/` (root) for the container.<br>
The container can create files/folders underneath that root, but it can never traverse upward past it.<br>
#### Network namespace
Each container has its own IP address, it cannot see host's IP address.<br>


### Control Groups (cgroups)
Namespaces handle visibility isolation, but not resource consumption.<br>
Without limits, containers sharing a kernel could starve each other of CPU, memory, or I/O. Cgroups solve this.<br>
A control group can be added per container (or group of containers), for example, CPU usage at 20% or memory usage at a fixed amount.<br>

**Together, namespaces (visibility isolation) + cgroups (resource limiting) are the two kernel primitives that make container runtimes like Docker possible.**

### How containers are created
Container runtime(Docker, Podman) requests new namespaces (mount, network, PID) from the host kernel.<br>
Host directory is created for that container and mounted as `/` for the new mount namespace.<br>
`/` is always created and the image decides what's inside the `/`<br>
Container is attached to network namespace and cgroups are applied for CPU and memory consumptions.<br>
Host kernel schedules the container's processes alongside processes from other containers and the host itself<br>