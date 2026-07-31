##  Set Up the Hypervisor Network Mode

In VirtualBox, VMware, or Hyper-V, set the VM's Network Adapter type:

- **Bridged Adapter:** Gives the VM its own IP directly on your physical home/office local network (same subnet as your router). Creates a separate device on the network 

- **NAT / Host-Only:** Keeps the VM inside a private virtual network managed by the hypervisor (e.g., `192.168.56.x`).