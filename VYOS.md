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


