# Using Intel's DPDK library for faster throughput
See https://github.com/Xilinx/open-nic-dpdk for how to install DPDK and update the DPDK drivers to patch the QDMA drivers used by Xilinx.

## Getting DPDK working
In general I just followed the instructions int he open-nic-dpdk page.
### Bind errors (using dpdk-devbind.py)
<ul>
<li>When using dpdk-devbind.py to bind to the board I initially got a bind error and dmesg reported 'Error -22'.
<br>FIX: Enable Vt-d support for the CPU in the BIOS.
<br><br>Once working then, after power-on, the only commands needed are to load the vfio-pc driver and bind the card to the driver:
<br>
<pre>
sudo modprobe vfio-pci
sudo /home/gwatson/dpdk-20.11/usertools/dpdk-devbind.py -b vfio-pci 01:00.0 01:00.1
</pre>
<li> dpdk-devbind.py doesn't bind my design
<br>dpdk-devbind.py worked fine binding the base onic-shell design (i.e. building from the onic-shell github repo), but would not bind to my NetFPGA design:
<pre>
$ sudo /home/gwatson/dpdk-20.11/usertools/dpdk-devbind.py -b vfio-pci 01:00.0 01:00.1
...
ValueError: Unknown device: 0000:01:00.0. Please specify device in "bus:slot.func" format
</pre> 
This occurs because the install instructions for DPDK (both the main DPDK site and open-nic-dpdk) suggests adding the line
<pre>
qdma = {'Class: '02', 'Vendor': '10ee', 'Device': '903f,913f', 'SVendor': None, 'SDevice': None}
</pre>
to dpdk-devbind.py. This is so the correct driver can be mapped to the card. But the default PCI Class in the NetFPGA-PLUS tree is '05'. You can find the Class of your design by running this command once you have a card with loaded bitfile (restart after programming):
<pre>$ lspci -Dvmmnnk -d 10ee:
Slot:   0000:01:00.0
Class:  Memory controller [0580]
Vendor: Xilinx Corporation [10ee]
Device: Device [903f]
SVendor:        Xilinx Corporation [10ee]
SDevice:        Device [0007]
Driver: vfio-pci
IOMMUGroup:     2
</pre>
Note that the Class reported is the Class (05) and the Subclass (80).
<br>Comment: PCI Class 05 is for Memory devices - Class 02 is Network devices. So not sure why this is not 02.
</ul>
