# CASPER tutorials wiki #


Welcome to the CASPER tutorials wiki page. Here you will find all the current tutorials for the ROACH, SNAP and SKARAB platforms.

It is recommended to start with the introduction tutorial for the platform of your liking, then do that platform's GBE tutorial and finally move onto the spectrometer or correlator tutorial.

## Tutorial Instructions ##
### Vivado ###
#### SNAP ####
* [Introduction Tut](https://casper.berkeley.edu/wiki/Introduction_to_Simulink_SNAP "SNAP Introduction Tut")
* [10GbE Tut](https://casper.berkeley.edu/wiki/Tutorial_10GBE_SNAP "SNAP 40GbE Tut")
#### SKARAB ####
* [Introduction Tut](https://casper.berkeley.edu/wiki/Introduction_to_Simulink_SKARAB "SKARAB Introduction Tut")
* [40GbE Tut](https://casper.berkeley.edu/wiki/Tutorial_40GBE_SKARAB "SKARAB 40GbE Tut")
* [HMC Tut](https://casper.berkeley.edu/wiki/Tutorial_HMC "SKARAB HMC Tut")
### ISE ###
#### ROACH1/2 ####
* [Introduction Tut](https://github.com/casper-astro/tutorials_devel/tree/workshop2017/ise/roach/tut_intro "ROACH Introduction Tut")
* [10GbE Tut](https://github.com/casper-astro/tutorials_devel/tree/workshop2017/ise/roach/tut_40gbe "ROACH 10GbE Tut")
* [Spectrometer Tut](https://github.com/casper-astro/tutorials_devel/tree/workshop2017/ise/roach/tut_hmc "ROACH HMC Tut")
* [Correlator Tut](https://github.com/casper-astro/tutorials_devel/tree/workshop2017/ise/roach/tut_hmc "ROACH HMC Tut")

## Environment setup ##

### OS ###

It is recommended to use Ubuntu 14.04. 16.04 has also been known to work, although the setup process can be a bit of a headache.

### Matlab and Xilinx ###

To use the tutorials you will need to install the versions of Matlab and the Xilinx tools particular to the hardware you plan to use. See the installation matrix below.

| Hardware | Matlab Version | Xilinx Version |
| --- | --- | --- |
| ROACH1/2 | 2012b | ISE 14.7 |
| SKARAB | 2016b | Vivado 2016.2 |
| SNAP | 2016b | viviado 2016.4 |
 
### Modifications to be run after installs ###

#### ROACH1/2 ####
Xilinx removed support for several hardware pcores we use for ROACH1/2 from ISE 14. So the current solution is to add the following pcores from the Xilinx 11 install to your `XPS_ROACH_BASE/pcores` folder or to your 14 install directory at `Xilinx/14.7/ISE_DS/EDK/hw/XilinxProcessorIPLib/pcore`.

[OPB pcores](https://www.dropbox.com/s/eq57n5td37yrwma/pcores_for_ise13.zip?dl=1 "OPB Pcores")

* bram_if_cntlr_v1_00_a
* bram_if_cntlr_v1_00_b
* ipif_common_v1_00_c
* opb_arbiter_v1_02_e
* opb_bram_if_cntlr_v1_00_a
* opb_ipif_v3_00_a
* opb_opb_lite_v1_00_a
* opb_v20_v1_10_c
* proc_common_v1_00_a

#### All installs ####

The syntax in the Xilinx Perl scripts is not supported under the Ubuntu default shell Dash.
Change the symbolic link sh -> dash to sh -> bash:
```shell
cd /bin/
sudo rm sh
sudo ln -s bash sh
```

Point gmake to make by creating the symbolic link gmake -> make:
```shell
cd /usr/bin/
sudo ln -s make gmake
```

If you are not getting any blocks in Simulink (Only seen in CentOS)
change the permissions on /tmp/LibraryBrowser to a+rwx:
```shell
chmod a+rwx /tmp/LibraryBrowser
```