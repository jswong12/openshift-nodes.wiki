# Introduction
This page provides the detailed process in converting a worker node in Red Hat OpenShift to a master (control plane) node.  The process involves updating the node labels and scheduling components.  For mission critical clusters, ensure a backup and a maintenance window is in place.

# Check System Requirements and Workloads
* Ensure the node has the adequate hardware configuration for a master/control plane node
* Verify the node is not hosting critical workload

# Node Change Steps
* Check the node configuration

`oc get nodes --show-labels`

* Cordon the worker node

`oc adm cordon <node-name>`

* Drain the node

`oc adm drain <node-name> --ignore-daemonsets --delete-emptydir-data`

* Remove the worker label

`oc label node <node-name> node-role.kubernetes.io/worker-`

* Add the master label

`oc label node <node-name> node-role.kubernetes.io/master=""`

* Taint the node

Adding a taint to the control plane node will prevent workloads from being scheduled.

`oc adm taint nodes <node-name> node-role.kubernetes.io/master=:NoSchedule`

* Update the machine config pool (optional)

* Verify the changes

` oc get nodes --show-labels`

* Add control plane components

The control plane components (etcd, API server, scheduler, etc.) should have been added and running automatically.  To verify, run the following:

`oc get pods -n openshift-etcd`

`oc get pods -n openshift-apiserver`

* Remove the node from the worker machine set (if applicable)

If a machine set is used for workers, update or delete the machine set to avoid automatic reconversion to a worker node

* Uncordon the node to make it schedulable again

`oc adm uncordon <node-name>`

* Validate the control plane functionality (API server stability, scheduling, etc.)

* Monitor the cluster health (optional)

`oc get co`

`oc get nodes`


