Paravirtualization
====================

**Paravirtualization** is a virtualization technique that presents a software interface to virtual machines that is similar, but not identical to that of the underlying hardware.

* to reduce the portion of the guest's execution time;
* allow the VMM to be simpler by relocating execution of critical tasks from the virtual domain to the host domain;
* reduce the overall performance degradation of machine-execution inside the virtual-guest.

Hypervisor
=================
A hypervisor is a piece of computer software, firmware or hardware that creates and runs virtual machines. It provides the virtualization of the underlying computer system, presents the guest operating systems with a **virtual operating platform** and manages the execution of the guest operating systems.

There are two types of hypervisor:
* native or bare-metal hypervisors
* hosted hypervisors

![Alt text](./Hyperviseur.png)

Citrix XenServer, VMware ESX/ESXi and Microsoft Hyper-V belong to type-1; VMware Workstation, VMware Player and VirtualBox belong to type-2.

Linux's Kernel-based Virtual Machine (KVM) are kernel modules that effectively convert the host operating system to a type-1 hypervisor, but because Linux is still general-purpose operating systems, KVM can also be categorized as type-2 hypervisors.

After CPU vendors added hardware virtualization assistance to their products, like Intel VT-x (codenamed Vanderpool), an alternative approach requires modifying the guest operating-system to make system calls to the hypervisor, rather than executing machine I/O instructions that the hypervisor simulates. This is called paravirtualization in Xen.




Virtualization can be achieved in software or hardware assisted:

* Software-based virtualization:

  Supporting technologies includes **binary translation**, **shadow key processor data structure**, **I/O device emulation**.

  But these techniques incur some performance overhead due to lack of MMU virtualization support.

* Hardware-assisted virtualization

  It include the assistance of CPU, GPU, chipset (IOMMU, SR-IOV);
  1. Intel virtualization (VT-x):

     The CPU flag for VT-x capability is "vmx"; in Linux, this can be checked via /proc/cpuinfo.

     With some motherboards, users must enable Intel's VT-x feature in the BIOS setup before applications can make use of it.

     Intel supports Extended Page Tables (EPT), a technology for page-table virtualization

  2. I/O MMU virtualization:

     IO-MMU allows guest virtual machines to directly use peripheral devices, such as Ethernet, accelerated graphics cards, and hard-drive controllers, through DMA and interrupt remapping.

     Intel's IOMMU is called "VT-d" (Virtualization Technology for Directed I/O), most HE processors have this feature.

  3. Network virtualization (VT-c):

     Intel's "VT-c" includes "VMDQ" (Virtual Machine Device Queues) and SR-IOV (PCI-SIG Single Root I/O Virtualization).
     * VMDQ offloads traffic sorting and routing from the hypervisor’s virtual switch to the Intel Ethernet Controller.
     * SR-IOV allows partitioning of a single Intel® Ethernet Server Adapter port into multiple virtual functions.
