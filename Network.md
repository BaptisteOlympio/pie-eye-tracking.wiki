Les conteneurs entre eux communiquent avec leurs adresses. Chaque conteneur et chaque ordinateur a sa propre adresse, c'est l'adresse IP.

Pour obtenir l'adresse ip sur windows dans le powershell : 
```Powershell
Get-NetIPAddress -AddressFamily IPv4 -InterfaceIndex $(Get-NetConnectionProfile | Select-Object -ExpandProperty InterfaceIndex) | Select-Object -ExpandProperty IPAddress
```
Donc tous les serveurs qui vont tourner sur Windows auront cette adresse. 