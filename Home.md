# Welcome to the NetFPGA-PLUS-GW wiki!

This is a wiki for my work on NetFPGA-PLUS - see https://github.com/NetFPGA/NetFPGA-PLUS/wiki for the base repo.
<br>This is just a list of various things I found useful when bringing up NetFPGA-PLUS.

## Things I had to change (from 2021 version) to be able to run designs
<br>/tools/settings - use new version of tools.
<br>hw/lib/common/constraints/au250_general.xdc - Some clock paths had changed (Xilinx IP) and some clock definitions were missing.
<br>hw/lib/common/hdl/top.v - use AU250 instead of AU280 (I have AU250)

## Things I changed to make my life easier (optional)
<br>hw/projects/reference_switch/hw/tcl/reference_switch.tcl - suppress subsequent warning messages after the first instance of the warning.

## Errors encountered and possible fixes
<ul>
<li>Error: application-specific initialization failed: couldn't load file "librdi_commontasks.so": libtinfo.so.5: cannot open shared object file: No such file or directory
<br>Fix: https://support.xilinx.com/s/article/76585?language=en_US
<li>Error: Problem running nf_test.py: version issue between scapy library and the cryptography library:

<br>ERROR: Loading module scapy.layers.ipsec
<br> 
 `File "/usr/lib/python3/dist-packages/cryptography/hazmat/bindings/openssl/binding.py", line 77, in _openssl_assert`
   `raise InternalError(`
`cryptography.exceptions.InternalError: Unknown OpenSSL error. This error is commonly encountered when another library is not cleaning up the OpenSSL error stack. If you are using cryptography with`
`another library that uses OpenSSL try disabling it before reporting a bug. Otherwise please file an issue at https://github.com/pyca/cryptography/issues with information on how to reproduce this. (`
`[_OpenSSLErrorWithText(code=310378599, lib=37, reason=103, reason_text=b'error:12800067:DSO support routines::could not load the shared library'), _OpenSSLErrorWithText(code=310378599, lib=37, reas`
`on=103, reason_text=b'error:12800067:DSO support routines::could not load the shared library'), _OpenSSLErrorWithText(code=126615813, lib=15, reason=786693, reason_text=b'error:078C0105:common libc`

<br>Fix: use latest versions of the libraries. such as (Jan 2024) Python 3.10.12, pip 23.3.2, cryptograph 41.0.7

<li>Error: I created a new library module in hw/lib/std but the simulation never located it.
<br>Fix: New modules in hw/lib need to be added to the top level Makefile in your $NFPLUS_FOLDER so that they are recompiled.
<br>Fix: Add the new module name to hw/projects/$NF_PROJECT_NAME/hw/tcl/$(NF_PROJECT_NAME)_sim.tcl
<br>Fix: Add the new module name to hw/projects/$NF_PROJECT_NAME/hw/tcl/export_registers.tcl   (in DEF_LIST)
<br>Fix: Update the IP_ASSIGNMENT section in hw/projects/$NF_PROJECT_NAME/hw/tcl/$(NF_PROJECT_NAME)_defines.tcl
</ul>

## Useful Docs
<ul>
<li>https://github.com/Xilinx/open-nic/blob/main/OpenNIC_manual.pdf
<li>Explanation of the <b>base</b> and <b>shell</b> partitions used in Au250 : <a href=https://xilinx.github.io/XRT/master/html/platforms_partitions.html> XRT information</a>
<li>Explanation of how/where <a href=https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Registers-Infrastrcture>registers are defined and the build flow</a>.
</ul>

## Useful debug tools
<ul>
<li> pcimem (https://github.com/billfarrow/pcimem)
<li> To verify that the Alveo board is registering with the PCIe bus enter the following Linux command in the terminal:
<pre>$ sudo lspci -vd 10ee:</pre>
<li> Get status (and PCIe BDF ID) of the Alveo card (doesn't require netFPGA)
<pre>$ xbmgmt examine</pre>
<li>To get the MAC addresses for the Alveo card: (replace 0000:01:00.0 with the PCIe BDF of your board)
<pre>sudo /opt/xilinx/xrt/bin/xbmgmt examine --report platform --device 0000:01:00.0</pre>
<li>e.g.
<pre>  Mac Address          : 00:0A:35:05:FE:80
                       : 00:0A:35:05:FE:81
</pre>
<li>Program the shell image - see https://docs.xilinx.com/r/en-US/ug1301-getting-started-guide-alveo-accelerator-cards/Programming-the-Shell-Partition-for-DFX-2RP-Platforms
<li>Xilinx Alveo Debug Page: https://xilinx.github.io/Alveo-Cards/master/debugging/build/html/README.html
</ul>

## Programming the board
Per Xilinx [KB article 71757](https://support.xilinx.com/s/article/71757?language=en_US) you may need to restore the board to its golden reference state under certain conditions:
<ul>
<li>Preparing to flash a different shell onto the card
<li>Preparing to upgrade or change the version of XRT installed on the host
<li>The card no longer appears on lspci after programming a custom image onto the card
</ul>

### Programming Flash via PCIE (not the USB cable)
<ul>
<li> Create .mcs file from .bit file. (Use tcl command from within Vivado)
<li> Program board (command assume BDF is 01:00:0 and Au250 board bar offset is 0x40000. (NOTE: You may need to restore the golden image to the flash if the current flash image does not support direct PCIe writes to the flash.)
<pre> sudo /opt/xilinx/xrt/bin/xbflash.qspi --primary your_file.mcs --card 01:00.0 --bar 0x0 --bar-offset 0x40000
</pre>
</ul>

#### xbflash: Restoring Golden Image and then updating to current XRT
If you want to use xbflash to program the flash (not USB cable), but xbflash does not see the card then you may need to restore the original golden image and then bring the SC image back up date to match your installed SC version. This should only happen if the base image does not provide PCIe access to the flash memory.
<br>Note: this is a two-step operation: 
<ul>
<li> Restore the golden image to the base. This image is old and will not match current XRT software.
See [KB article 71757](https://support.xilinx.com/s/article/71757?language=en_US) for info on how to do this.
<pre>e.g. $ sudo /opt/xilinx/xrt/bin/xbmgmt program --revert-to-golden --device 01:00.0</pre>
<li> Update image to match Satellite Controller image (SC). See User Guide 1301 at https://docs.xilinx.com/r/en-US/ug1301-getting-started-guide-alveo-accelerator-cards/XRT-and-Deployment-Package-Installation-Procedures-on-Ubuntu
<pre>e.g. sudo /opt/xilinx/xrt/bin/xbmgmt program --base --device 01:00.0</pre>
You can check the installed image version with
<pre> xbmgmt examine -r platform </pre>
</ul>
After which you should see something like:
<pre>
$ sudo /opt/xilinx/xrt/bin/xbmgmt examine -d 01:00.0

[0000:01:00.0] : xilinx_u250_gen3x16_base_4

Flash properties
  Type                 : spi
  Serial Number        : 213204938004

Device properties
  Type                 : u250
  Name                 : AU250A64G
  Config Mode          : 0x7
  Max Power            : 225W

Flashable partitions running on FPGA
  Platform             : xilinx_u250_gen3x16_base_4
  SC Version           : 4.6.21
  Platform UUID        : F8DAC62E-49D9-B0AA-E9FC-6F260D9D0DFB
  Interface UUID       : 807A580E-5F50-7D48-484D-26C2217AA787

Flashable partitions installed in system
  Platform             : xilinx_u250_gen3x16_base_4
  SC Version           : 4.6.21
  Platform UUID        : F8DAC62E-49D9-B0AA-E9FC-6F260D9D0DFB

  Platform             : xilinx_u250_gen3x16_xdma_shell_4_1
  Logic UUID           : 12C8FAFB-0632-499D-B1C0-C6676271B8A6
  Interface UUID       : 807A580E-5F50-7D48-484D-26C2217AA787


  Mac Address          : 00:0A:35:05:FE:80
                       : 00:0A:35:05:FE:81

</pre>
Note that in the section "Flashable partitions installed in system" there is a base image (xilinx_u250_gen3x16_base_4) and a compatible shell image (xilinx_u250_gen3x16_xdma_shell_4_1).  If the shell image is not compatible with the base then you will not see a shell image listed (see Xilinx User Guide UG1301).

# Debugging ioctl issues
Useful post: https://stackoverflow.com/questions/31698765/which-driver-is-handling-my-ioctl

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

