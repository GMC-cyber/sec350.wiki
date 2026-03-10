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


