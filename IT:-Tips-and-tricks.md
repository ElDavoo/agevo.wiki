convertire la porta wan ethernet in porta lan:   
In /usr/lib/lua/wansensing/scripthelpers.lua:   
  
Trovare la funzione:  
--- Checks if a l2 device has carrier  
-- @param l2intf the interface name (netdevice interface name)  
-- @return {boolean} whether the given interface has carrier or not  
M.l2HasCarrier = function(l2intf)  
local status, carrier = pcall(run_checkLinkState,l2intf)  
if status and carrier == 'up' then  
       return true  
    else  
       return false  
    end  
end  
  
Aggiungere il seguente dopo la linea local status  
    if l2intf == 'eth4' then  
       return false  
    end  
  
Riavviare  
Gli script configureranno automaticamente uci, vlan e compagnia