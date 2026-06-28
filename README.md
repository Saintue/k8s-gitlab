Kubernetes Cluster Deployment with Ansible

This project provides an automated infrastructure deployment solution that provisions and configures four virtual machines as a fully functional Kubernetes cluster using Ansible. The deployment includes container runtime setup, Kubernetes cluster initialization, worker node integration, and essential networking configuration.

Architecture
The infrastructure consists of four VMs with the following roles:

1 Control Plane Node - Kubernetes master/control plane
2 Worker Nodes - Kubernetes worker nodes for running workloads
1 gitlab node


Features
Automated VM Provisioning - Seamless setup of all four virtual machines
Complete Kubernetes Installation - Full cluster deployment including kubelet, kubeadm, and kubectl
Container Runtime - Docker installation and configuration
Worker Node Integration - Automatic addition of worker nodes to the cluster
Network Configuration - Flannel CNI setup for pod networking
GitLab Integration - Optional GitLab deployment for CI/CD pipelines

How to get started:
vagrant up to set up 4 VM's
set up ansible cfg: export ANSIBLE_CONFIG=/mnt/e/vagrant-ansible/ansible.cfg
then apply playbooks:
- ansible-playbook playbooks/docker-setup.yml # install docker on k8s machines
- ansible-playbook playbooks/kubernetes-prep.yml # prep for k8s instalation 
- ansible-playbook playbooks/kubernetes-cluster-init.yml # cluster init
- ansible-playbook playbooks/kubernetes-configure-kubelet.yml # network configuration for cluster
- ansible-playbook playbooks/kubernetes-add-user.yml # add user for cluster usage
- ansible-playbook playbooks/kubernetes-install-flannel.yml # flannel instalation
- ansible-playbook playbooks/kubernetes-add-worker.yml # join workers in cluster
- ansible-playbook playbooks/gitlab/gitlab.yml # this playbook must be played twice. 1st one is gitlab instalation, its gonna end with failed state, 2nd one is gitlab reconfigure



This setup was created to run locally, so there is self-signed certificates
