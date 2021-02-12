This wiki provides information on how to build motr from source and then run a cluster of motr nodes.

## Perquisites

1.  Create a fresh VM with CentOS 7.8.2003. ( Note: These steps were tested on Windows Hyper-V and VMware Workstation Pro 16, but should in theory work on any hypervisor)
2.  Follow the steps outline in this [guide](https://github.com/Seagate/cortx-motr/blob/main/doc/Quick-Start-Guide.rst) to build Motr from sources on your node.

## Procedure

1.  Clone your VM N times ( Note: This guide was tested with 2 nodes and 3 nodes, but in theory this should work for any N number of nodes )
2.  On one of the nodes in your cluster, it doesn't matter which node you choose, we will call this node the master for ease of naming. Follow the [HARE installation guide](https://github.com/Seagate/cortx-hare/blob/main/README.md). Once you get to the [Quick Start](https://github.com/Seagate/cortx-hare/blob/main/README.md) you can return to this guide and continue with the next step below.
3.  Configure your CDF ( cluster description file ) to "point" to all nodes in your cluster: