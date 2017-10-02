Il nome prodotto è AGEVO, detto anche DGA 4130  
L'ultima versione software è AGTEF_1.0.3  
Il codice della board è VBNT-K  
Il software è una versione modificata di OpenWrt  

Queste sono le informazioni quando si fa il login in una shell:

Product: vbnt-k_ti  
Release: Aqua (16.3)  
Version: 16.3.7636-2781008-20170411105953-718b590506a915e24be58946f4755c0c617d9c8d  


Hash config:         718b590506a915e24be58946f4755c0c617d9c8d  
Hash openwrt:        6c42ccd019341602a510e4984926f77957cec937  
Hash kernel:         0fbe1548eadea50c295b8b839aee7a52668c8325  
Hash packages:       0f8aa1264d7a3bf6e4304f0f8ddfdabc4ddac7e4  
Hash technicolor:    12432aba3b37fe3a9fda3bd9cc4e8da3fa5fbb40  
Hash routing:        7b853f235ce96cd14f3abaebf9253c5ca7f72f7d  
Hash lte:            91e34310893a4c4e7a9093cd3866924c285deb6b  
Hash custo:          27310c4b16dc4c0fbdfc8d2591680dc10a609083  
Hash mindspeed:      91b6a7a4d703268d6023c3a58da3d33fc62e7ed8  

Bootloader: 16.11.1013-0000000-20160314084347-870409210027d7bcfa4d54666160c0bb5322e291  

 
root@modemtim:~# cat /proc/cpuinfo    
Processor	: ARMv7 Processor rev 1 (v7l)    
processor	: 0  
BogoMIPS	: 1990.65  

processor	: 1  
BogoMIPS	: 1990.65  

Features	: swp half thumb fastmult edsp tls   
CPU implementer	: 0x41  
CPU architecture: 7  
CPU variant	: 0x4  
CPU part	: 0xc09  
CPU revision	: 1  

Hardware	: BCM963138
Revision	: 0000
Serial		: 0000000000000000


Un bel bootlog:  
https://pastebin.com/adPXbuER

Configurazione del kernel:  
https://github.com/ElDavoo/agevo/blob/master/config  

root@modemtim:~# cat /proc/mtd /proc/partitions  
dev:    size   erasesize  name  
mtd0: 10000000 00020000 "brcmnand.0"  
mtd1: 02c60000 00020000 "rootfs"  
mtd2: 05920000 00020000 "rootfs_data"  
mtd3: 05000000 00020000 "bank_1"  
mtd4: 05000000 00020000 "bank_2"  
mtd5: 00020000 00020000 "eripv2"  
mtd6: 00040000 00020000 "rawstorage"  
major minor  #blocks  name  
  
  31        0     262144 mtdblock0  
  31        1      45440 mtdblock1  
  31        2      91264 mtdblock2  
  31        3      81920 mtdblock3  
  31        4      81920 mtdblock4  
  31        5        128 mtdblock5  
  31        6        256 mtdblock6  
root@modemtim:~#   
