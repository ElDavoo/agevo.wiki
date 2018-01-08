Di default opkg punta a una repository interna di technicolor (ovviamente non disponibile), ossia  
http://downloads.openwrt.org/chaos_calmer/15.05.1/brcm63xx-tch/VBNTK/packages  

Però abbiamo avuto un repository custom!http://brcm63xx-tch.ddns.net  
Che ora è https://repository.ilpuntotecnicoeadsl.com/files/roleo/public/agtef/brcm63xx-tch/packages  

Quindi potete modificare /etc/opkg/distfeeds.conf e metterci:  
src/gz chaos_calmer_base http://brcm63xx-tch.ddns.net/base  
src/gz chaos_calmer_packages http://brcm63xx-tch.ddns.net/packages  

ATTENZIONE però: I pacchetti legati al kernel (quindi kernel e kmod*) non funzioneranno. Non installateli!  