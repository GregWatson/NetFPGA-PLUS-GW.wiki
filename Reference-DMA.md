## Name
reference_dma
## Location
hw/projects/reference_dma

## IP Cores

  * NetFPGA-PLUS Specific cores
    * [xilinx open-nic-shell](https://github.com/Xilinx/open-nic-shell)
    * nf_data_sink

## Software

  * [Xilinx open-nic-driver](https://github.com/Xilinx/open-nic-driver)

## Description

This Reference DMA module was developed to measure accurately the DMA performance in the outbound (host to card) direction.

The **Xilinx-provided QDMA subsystem in open-nic-shell** serves as a DMA engine for the NetFPGA PLUS reference designs. It includes QDMA IP, a DMA engine and AXI4 Interconnect module. The open-nic-driver manages the QDMA module which handles the transfer of packets from host memory across the PCIe bus to the card memory. Once a packet is in the card the QDMA tries to send it to the CMAC (Ethernet) ports as fast as possible. This Reference DMA design uses an instance of the nf_data_sink module which measures the observed rate of data transferred from the card DMA to the CMAC ports.

The nf_data_sink module has a passive (observer) interface that connects to an AXI4 interface at the output of the DMA. As such, nf_data_sink could be used to monitor the performance of any AXI4 interface.

### Testing

1. Make sure you clone the latest version of the NetFPGA package. Please ensure that you have the necessary packages installed. The current testing infrastructure is Python based.
```
$ git clone https://github.com/NetFPGA/NetFPGA-PLUS.git
```

2. Make sure the ${NFPLUS_FOLDER}/tools/settings.sh file is updated in your system. 

 Check if the variables like <tt>NFPLUS_FOLDER, NF_DESIGN_DIR, BOARD_NAME </tt> are set in the right path, e.g.:
```
export NF_PROJECT_NAME=reference_dma
``` 

 To set up the environment variables, source both relevant settings files, e.g.:
```
source ~/NetFPGA-PLUS/tools/settings.sh
source /tools/Xilinx/Vivado/2023.2/settings64.sh
```

3. Do a `make` only the first time when you have a fresh repository. It is not necessary to repeat this `make` every time you want to build a new project unless you have made any changes to the IP cores. This will build all cores, including nf_data_sink.
<pre>
[root@nf-test109 ~]# cd $NFPLUS_FOLDER 
[root@nf-test109 NetFPGA-PLUS]# make 
</pre>


4. Please follow the CAM instructions in the [Building Your First Project page](https://github.com/NetFPGA/NetFPGA-PLUS/wiki/Building-Your-First-Project).
 **Note**: The CAM core must be generated prior to running this project.

5.Compile the project to create the required bitfile reference_dma.bit.
<pre>
$ make -C $NF_DESIGN_DIR/hw
</pre>

6. Program the FPGA with the right bitfile using xsdb (Xilinx tool).

 * If you want to run the Hardware tests with the pre-existing bitfile provided in the base repo:
```
[root@nf-test109 reference_switch]# cd bitfiles
[root@nf-test109 bitfiles]# xsdb
```
 On the xsdb console, use `fpga -f reference_dma.bit` to program the FPGA with the bitfile. Reboot the machine (do *NOT* power cycle). 

 * If you want to create your own bitfile and run the Hardware tests:
<pre>
[root@nf-test109 reference_dma]# make
[root@nf-test109 reference_dma]# cd bitfiles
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
To compile a driver you must have the correct header files installed that match your kernel.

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


