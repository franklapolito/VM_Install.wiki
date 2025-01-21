# Preparing VM
***
### Steps Needed to Prepare VM for install
* **SSH into the new instance, stop the firewall:**
  * Ubuntu: `sudo service ufw stop`
  * RHEL: `service firewalld stop`
* **Install MicroK8s**
  * `sudo snap install microk8s --classic` (for more: [MicroK8s.io](https://microk8s.io/))
* **(For RHEL/Rocky/CentOS Only):**
  * `sudo yum install epel-release`
  * `sudo yum install snapd`
  * `sudo systemctl enable --now snapd.socket`
  * `sudo ln -s /var/lib/snapd/snap /snap`
* **For All Installations:**
  * Configure for your user: `sudo usermod -a -G microk8s 'whoami'`
  * `newgrp microk8s`
* **Enable the proper services:**
  * `microk8s enable hostpath-storage`
  * `microk8s status --wait-ready`
* **Assign the IP address to MicroK8s:**
  * Get the **INTERNAL IP Address** (Note: This is NOT the public IP address.)
  * Enable metallb and assign the internal IP as the assigned range: `microk8s enable metallb`
  * Your IP will be the internal IP followed by `/32`
  * Here’s an example output:    
`# microk8s enable metallb`   
`Infer repository core for addon metallb`    
`Enabling MetalLB`   
`Enter each IP address range delimited by comma (e.g. '10.64.140.43-10.64.140.49,192.168.0.105-192.168.0.111'):10.0.0.4/32`
* **Use Generic kubctl for Microk8s:**   
  * Install kubectl: `sudo snap install kubectl --classic`   
  * Install helm: `sudo snap install helm --classic`   
  * Configure the local cluster: `microk8s config >  ~/.kube/config`  
  * Assign the local cluster as default operations: `kubectl config use-context microk8s`  



