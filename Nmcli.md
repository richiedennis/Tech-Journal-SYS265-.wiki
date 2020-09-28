How to configure Static IP Address with NMCLi
1. List active connections with: _nmcli connection_
2. Assign ipv4 address to proper interface with command: _nmcli con mod (interface, ex. ens192) ipv4.addresses (ip ex. 10.0.5.234)_
3. Assign gateway using a similar command: _nmcli con mod (interface) ipv4.gateway (gateway)_
4. Now save the changes and reload: _nmcli con up (interface)_