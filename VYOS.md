my 2 vyos boxes are different

<img width="880" height="1009" alt="image" src="https://github.com/user-attachments/assets/0b5c1a23-2132-4871-91c6-1dcc96a2e649" />

<img width="891" height="716" alt="image" src="https://github.com/user-attachments/assets/8ce5adcc-f0bb-480d-a05d-d946bac7bc9c" />




basic commands

```
configure
commit
save
exit
```

set hostname

```
set system host-name replacewithhostname
```

setting up interfaces

```
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet ethX address IPADDRESS/MASK
show interfaces
```

set a static route

```
set protocols static route 0.0.0.0/0 next-hop 0.0.0.0
```

set dns

```
set system name-server 0.0.0.0
```

NAT Forwarding

```
set nat source rule 10 description ""
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 0.0.0.0/0
set nat source rule 10 translation address masquerade
```

DNS Forwarding

```
set service dns forwarding listen-address 0.0.0.0
set service dns forwarding allow-form 0.0.0.0/0
set service dns forwarding system

```

adding user/password
 
```
set system login user <username> authentication plaintext-password <new_password>
```

<img width="1620" height="714" alt="image" src="https://github.com/user-attachments/assets/d4906b45-81f4-4115-9cca-c23153ce5836" />


Configuring RIP

on fw01

```
set protocols rip interface eth1
set protocols rip network 172.16.50.0/29
```

on fw-mgmt

```
set protocols rip interface eth0
set protocols rip network '172.16.200.0/28'
```

Firewall Zones creation

start with declaring the zone

```
set firewall zone WAN
```

add a interface

fw01

```
set firewall zone WAN interface eth0
```

fw-mgmt

```
set firewall zone WAN member interface eth0
```

Firewalls

add default action 

```
set firewall ipv4 name WAN-to-DMZ default-action drop
```
add logging if firewall is tripped

fw01 not working?

```
set firewall ipv4 name WAN-to-DMZ enable-default-log
```

fw-mgmt

```
set firewall ipv4 name WAN-to-DMZ default-log
```

adding Firewalls to Zones

```
set firewall zone WAN from DMZ firewall name DMZ-to-WAN
```

Firewall Rule creation

you must add a action

```
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
```
then add qualifiers

```
set firewall ipv4 name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1514-1515
set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name MGMT-to-LAN rule 1 state established
```

Exporting the firewall configurations

```
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
```

Port Forwarding

```
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 destination port 22
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
```
