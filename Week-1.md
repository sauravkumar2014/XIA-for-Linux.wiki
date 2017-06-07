**AIM** : To add basic datastructures need by every principal and some unique to ether principal along with the functions provided over the XIA-wiki page.(https://github.com/AltraMayor/XIA-for-Linux/wiki/How-to-write-a-principal).
* xip_rt_iops
* xip_ether_ctx
* fib_xid_ether_local
* fib_xid_ether_main
* ether_all_rt_eops
* ether_rt_proc
* makefile
* kconfig
* xia_ether_init
* xia_ether_exit

**SUMMARY** : My first week's work is just according to what i planned and stated above. All of the datastructures/functions listed above have beem implemented. Here is the final work summary
* Module initialization and removal functions have been defined.
* Registeration of ether principal as a network subsystem have been coded along with its pernet operations.(not the subfunctions)
* Datastructures stated above have been defined in ether.h or ether.c
* Some conversion functions like fxid_lether(fib_xid to fib_xid_ether_local),fxid_mether,ctx_ether have also been completed.