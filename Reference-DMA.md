## Name
reference_dma
## Location
hw/projects/reference_dma

## IP Cores

  * NetFPGA-PLUS Specific cores
    * [xilinx open-nic-shell](https://github.com/Xilinx/open-nic-shell)
    * [switch_output_port_lookup](https://github.com/NetFPGA/NetFPGA-PLUS/wiki/Learning-Switch-Output-Port-Lookup)
    * [output_queues](https://github.com/NetFPGA/NetFPGA-PLUS/wiki/NIC-Output-Port-Lookup)
    * [input_arbiter](https://github.com/NetFPGA/NetFPGA-PLUS/wiki/Input-Aribter)

## Software

  * [Xilinx open-nic-driver](https://github.com/Xilinx/open-nic-driver)

## Description

The division of the hardware into modules was hinted at in the previous section. Understanding these modules is essential in making the most of the available designs. The reference projects in NetFPGA platform, including the Switch, all follow the same modular structure. This design is a pipeline where each stage is a separate module. 

The CMAC subsystem on Xilinx open-nic-shell sends received packet to the **input arbiter** module via nf_mac_attachment. The input arbiter has three input interfaces: two from the CMAC subsystem on open-nic-shell and one from  QDMA subsystem on open-nic-shell. Each input to the arbiter connects to an input queue, which is in fact a small fall-through FIFO. 
The simple arbiter rotates between all the input queues in a round robin manner, each time selecting a non-empty queue and writing one full packet from it to the next stage in the data-path, which is the **output port lookup module**.

The **output port lookup module** is responsible for deciding which port a packet goes out of. After that decision is made, the packet is then handed to the output queues module. The lookup module implements a
simple learning CAM, implemented using [Xilinx's CAM core](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/NetFPGA-SUME-TCAM-IPs). Packets with unknown destination MAC address are broadcasted. 
 
Once a packet arrives to the **output_queues** module, it already has a marked destination (provided on a side channel - The TUSER field). According to the destination it is entered to a dedicated output queue.
There are five such output queues: one per each 10G port and one to the DMA block. Note that a packet may 
be dropped if its output queue is full or almost full. When a packet reaches the head of its output queue, it is sent to the corresponding output port, being either CMAC subsystem or the QDMA subsystem. The output queues are arranged in an interleaved order: one physical Ethernet port, one DMA port etc. Even queues are therefore assigned to physical Ethernet ports, and odd queues are assigned to the virtual DMA ports.

The **QDMA subsystem on open-nic-shell** serves as a DMA engine for the reference switch design. It includes QDMA IP, a DMA engine and AXI4 Interconnect module.  

### Testing

1. Make sure you clone the latest version of the NetFPGA package. Please ensure that you have the necessary packages installed. The current testing infrastructure is Python based.
```
$ git clone https://github.com/NetFPGA/NetFPGA-PLUS-dev.git
```

2. Make sure the ${NFPLUS_FOLDER}/tools/settings.sh file is updated in your system. 

 Check if the variables like <tt>NFPLUS_FOLDER, NF_DESIGN_DIR, BOARD_NAME </tt> are set in the right path, e.g.:
```
export NF_PROJECT_NAME=reference_switch
``` 

 To set up the environment variables, source both relevant settings files, e.g.:
```
source ~/NetFPGA-PLUS-dev/tools/settings.sh
source /tools/Xilinx/Vivado/2020.2/settings64.sh
```

3. Do a `make` only the first time when you have a fresh repository. It is not necessary to repeat this `make` every time you want to build a new project unless you have made any changes to the IP cores. 
<pre>
[root@nf-test109 ~]# cd $NFPLUS_FOLDER 
[root@nf-test109 NetFPGA-PLUS-dev]# make 
</pre>


4. Please follow the CAM instructions in the [Building Your First Project page](https://github.com/NetFPGA/NetFPGA-PLUS/wiki/Building-Your-First-Project).
 **Note**: The CAM core must be generated prior to running this project.

5.Compile the project.
<pre>
$ make -C $NF_DESIGN_DIR/hw
</pre>

6. Program the FPGA with the right bitfile using xsdb (Xilinx tool).

 * If you want to run the Hardware tests with the pre-existing bitfile provided in the base repo:
```
[root@nf-test109 reference_switch]# cd bitfiles
[root@nf-test109 bitfiles]# xsdb
```
 On the xsdb console, use `fpga -f reference_switch.bit` to program the FPGA with the bitfile. Reboot the machine. 

 * If you want to create your own bitfile and run the Hardware tests:
<pre>
[root@nf-test109 reference_switch]# make
[root@nf-test109 reference_switch]# cd bitfiles
[root@nf-test109 bitfiles]# xsdb
</pre>
 On the xsdb console, use `fpga -f reference_switch.bit` to program the FPGA with the bitfile. Reboot the machine. 

7. Check if the bit file is loaded using the following command. 
<pre>
[root@nf-test109 scripts]# lspci –vxx | grep Xilinx
</pre>
 If you don't see the Xilinx device, you need to reprogram the FPGA and reboot as mentioned earlier.

8. Build the driver for the NetFPGA PLUS board.
```
[root@nf-test109 ]# cd ${NFPLUS_FOLDER}/sw/driver/
[root@nf-test109 ]# make
[root@nf-test109 ]# insmod open-nic-driver/onic.ko
```

 Then run `ifconfig -a` to check if you are able to see the 'nfX' interfaces. 

9. Running the test

 The top level file <tt>nf_test.py</tt> file can be found inside <tt>NetFPGA-PLUS-dev/tools/scripts</tt>. Tests are run using the <tt>nf_test.py</tt> command followed by the arguments indicating if it is a hardware or simulation test and what is the specific test that we would like to run. So when running the test, test mode should be specified (<tt>sim</tt> or <tt>hw</tt>). For instance:
<pre>
[root@nf-test109 scripts]#./nf_test.py hw --major learning --minor sw 
</pre>
or
<pre>
[root@nf-test109 scripts]#./nf_test.py sim --major learning --minor sw 
</pre>
 For a complete list of arguments type <tt>./nf_test.py --help</tt>.

You can find more information related to hardware and simulation tests here: 
* [Simulation tests](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/NetFPGA-SUME-Simulations)
* [HW tests](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/Hardware-Tests). 

The test infrastructure is based on the python. You can find the tests inside the <tt>projects/{project_name}/test</tt> folder.


