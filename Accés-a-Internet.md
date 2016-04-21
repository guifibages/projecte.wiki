# Descripció
Router de sortida a Internet de l'associació. Té un bridge amb els [[rangs públics|Adreçament IP#públic]] de l'associació.

Adreça: 10.228.45.1

Els socis connecten a el mitjançant un túnel xifrat per la xarxa Guifi o per una VLAN els clients FTTH.

# Barcelona

Adreces: 5.10.206.1, 2a00:1508:5100::1, 10.228.45.1
Protocol túnels: [SSTP][] per clients Mikrotik. L2TP i OpenVPN disponibles per interoperabilitat.

# Cabrianes
Equipameng a extingir

MikroTik CCR1016-12G cedit per la Fundació Guifi.

Adreça: 10.228.19.80
Protocol túnels: [PPTP][]

[SSTP]: http://wiki.mikrotik.com/wiki/Manual:Interface/SSTP#SSTP_Client
[PPTP]: http://wiki.mikrotik.com/wiki/Manual:Interface/PPTP#PPTP_Client
