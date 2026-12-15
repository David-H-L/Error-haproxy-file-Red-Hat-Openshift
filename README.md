# Error file haproxy Red Hat Openshift
Troubleshooting to install openshift

When you try to install openshift and see that the master nodes are NotReady, check inside the master nodes to see if the HAProxy file is there.

You can run the following command to check:

•	ls -la /etc/haproxy/

If you don't find any HAProxy file on your master nodes, apply the HAProxy manifest on the bootstrap node.
