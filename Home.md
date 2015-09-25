Welcome to the virt-note wiki!

Virtualization is a general conception. It maybe happens in several levels: platform, OS, application:

* Platform Virtualization

  It hides the physical characteristics of a computing platform from the users, presenting instead another abstract computing platform.

  The software that controlled virtualization was called a  "hypervisor".

  Platform virtualization includes:
  1. Full Virtualization: simulates enough hardware to run the unmodified guest os.
  2. Hardware-assisted virtualization: the hardware provides architectural support that facilitates building a hypervisor and allows guest OSes to be run in isolation.
  3. Paravirtualization: requires guest os to be explicitly modified for the para-API.    


* OS Level Virtualization

  Kernel of an operating system allows for multiple isolated user-space instances, which may look and feel like a real server from the point of view of its owners and users.

  Linux container is such kind of virtualization technique.

* Application Virtualization:
  It is some kind of technique of sandbox.
  For more information, please check https://en.wikipedia.org/wiki/Application_virtualization.

In this document, we mainly cover platform virtualization, some OS virtualization (like LXC and docker based on it), no application virtualization covered.
