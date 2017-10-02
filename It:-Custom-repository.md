Di default opkg punta a una repository interna di technicolor (ovviamente non disponibile), ossia  
http://downloads.openwrt.org/chaos_calmer/15.05.1/brcm63xx-tch/VBNTK/packages  

Però abbiamo un repository custom!  
Io (ElDavo) ho fatto i pacchetti, rolleo ha creato Packages e aezakmi123 sta hostando il tutto .  
I pacchetti li ho fatti estraendo i pacchetti mvebu e cambiando la linea architecture.  
http://brcm63xx-tch.ddns.net  

Quindi potete modificare /etc/opkg/distfeeds.conf e metterci:  
src/gz chaos_calmer_base http://brcm63xx-tch.ddns.net/base  
src/gz chaos_calmer_packages http://brcm63xx-tch.ddns.net/packages  

ATTENZIONE però: I pacchetti legati al kernel (quindi kernel e kmod*) non funzioneranno. Non installateli!  