# Containers: 

* 1979: Chroot (Unix V7) - Restricted File Access 
* 2000: FreBBelk Jails - Process and Network Isolation 
* 2004: Solaris Zones - Resource & OS-level Virtualization 
* 2008: LXC (Linux Containers) - Cgroups & Namespaces in Kernel 
* Present: Docker - User-Friendly Packaging and CLI

***

## The Problem: "It works on my machine" 

* Concept - Software dependencies vary across environments (Dev, QA, Prod). 
* Context - A developer hands a laptop to a server admin because the code works locally but fails in production. 
* Solution - Containerization packages 

***

# VMs vs. Containers (Architecture) 

* Virtual Machines - Heavy 

* Containers - Light

Key Point: Containers share the Host OS kernel; VMs require a full Operating System stack for every instance. 

*** 

# The Power of Containers: Real-World Applications: 

* Microservices - Breaking monoliths into independent services (Netflix, Uber, etc.) 
* Orchestration - Managing thousands of containers automatically (Kubernetes) 
* CI/CD Pipelines - Ephemeral build environments that vanish after testing (Jenkins)
* AI/ML - Packaging complex Python/CUDA dependencies 

***

# Key Terminology: 

## Image vs. Container:

## Image: (The Class/Cookie Cutter)

* Read-only template 
* Built from immutable layers

## Container: (The Object/Cookie)

* Runnable Instance
* You can run multiple instances from one image 
* If you delete a container, the image remains. 

## The Dockerfile

Starts from current working directory, and ends in current working directory. 

## Networking & Isolation 

* Networking (port-mapping): 

* Isolation (PID namespace): 

***

# The Docker Workflow: 

1. Code - Write app and Dockerfile
2. Build - Compile Dockerfile into an image
3. Run - 
4. 

***

# Introduction to Docker Compose: 

Problem 1: Complex apps (Fronted + Backend + DB) require manual linking 

# Docker Compose Workflow: 

1. 