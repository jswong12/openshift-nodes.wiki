# Introduction
This page provides detailed steps to adding Control Nodes to an existing Red Hat OpenShift cluster.

# Prerequisites
* Ensure the new nodes meet the hardware requirements (CPU, RAM, storage).
* Prepare DNS records and load balancer configurations if needed.
* Ensure the new nodes have network connectivity to the existing cluster and falls within the cluster CIDR
* Prepare the original Red Hat CoreOS (RHCOS) ISO from the original installation.
  * Note: If the node is being added through the OpenShift Web Console, a new ISO will be generated
* Ensure the new nodes have access to the cluster's API and ingress endpoints.
* Ensure the SSH PEM key is available.

# Installation Methods
Depending on the original deployment method (Assisted Installer, IPI, or UPI), the new node might be added through the Red Hat [console](https://console.redhat.com/openshift).

# Using the OpenShift Console
1. Log onto the Red Hat OpenShift [Console](https://console.redhat.com/openshift).
2. Navigate to the cluster.
![image](https://github.com/user-attachments/assets/dfe1f93f-443e-4495-8cf6-8ca65fc10643)
3. Select the cluster.
4. Navigate to the "Add Hosts" tab.
![image](https://github.com/user-attachments/assets/80dd5c6e-71cb-45a5-8975-37e9217e3626)
5. Click on the "Add hosts" button.
![image](https://github.com/user-attachments/assets/4c0a4e81-a85e-46b9-9ce1-98b5021e9a44)
6. Follow the instructions in the "Add Hosts" dialog boxes.
![image](https://github.com/user-attachments/assets/5886a3de-3bd5-4e94-a659-2e3342119527)
7. Enter the networking details (Static, Cluster CIDR, DNS, MAC Address, PEM key, etc.)
8. Download the new ISO.
9. Boot up the new nodes using the ISO.
10. When new new node appears in Host Discovery, change it to a "Control Plane" node.
![image](https://github.com/user-attachments/assets/bfac9476-7a2c-481a-bb0b-d681cca7f7fe)
11. Click on "Install ready hosts" to complete the installation.  When completed, it should say "Installed" on the status.
![image](https://github.com/user-attachments/assets/bfce6ac5-75b4-4b90-9b26-0db95034e91f)
12. Go to the OpenShift web console and approve the join request.
![image](https://github.com/user-attachments/assets/c80b03ce-1fe9-4838-a312-385dcd744246)

# Using the CLI Installation Method 
1. Ensure that the kubeconfig is in the .kube direcotry or login via the token.
2. Download the OpenShift Installer from the OpenShift [Console](https://console.redhat.com/openshift).
![image](https://github.com/user-attachments/assets/6d319961-decd-40d7-b946-b70a3f452d86)
2. Copy the "openshift-install" executable to /usr/local/bin and ensure that it is executable and has the proper permissions.
3. Generate a new install config
`openshift-install create manifests --dir=/path/to/cluster/dir`
4. The following should then appear.

![image](https://github.com/user-attachments/assets/43c63e6d-4632-4b99-b706-1049c3d1fc3f)

5. Follow the instructions to add the control plane node.
