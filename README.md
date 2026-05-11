# cloud-engineering-challenge
Cloud Computing: The on-demand delivery of computing power, database storage, and applications via the internet with pay-as-you-go pricing.

DevOps: A set of practices that combines software development (Dev) and IT operations (Ops) to shorten the systems development life cycle and provide continuous high quality.

Docker vs. Kubernetes: Docker is used to create and run containers (packaging an app with its dependencies). Kubernetes is an orchestrator used to manage, scale, and schedule hundreds or thousands of those containers.

Linux in Cloud: Most cloud infrastructure (AWS, Azure, Google Cloud) runs on Linux. Understanding the kernel, file systems, and CLI is essential for managing cloud servers and automation.

If a cloud server becomes inaccessible, check these three things first:

Network Connectivity (Ping/SSH): Use ping or attempt an ssh connection to see if the server is even reachable.

Security Groups/Firewalls: Check if the cloud provider's firewall (like an AWS Security Group) is blocking Port 22 (SSH) or Port 80/443 (Web).

Instance Status: Check the cloud console to see if the instance is "Running" or if it has failed its hardware status checks
