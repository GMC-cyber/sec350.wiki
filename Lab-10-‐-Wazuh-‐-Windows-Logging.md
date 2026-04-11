# fw-mgmt

fw rules to allow ad

```
set firewall ipv4 name LAN-to-MGMT rule 100 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 100 description 'AD DS - DNS to mgmt02'
set firewall ipv4 name LAN-to-MGMT rule 100 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 100 destination port '53'
set firewall ipv4 name LAN-to-MGMT rule 100 protocol 'tcp_udp'
set firewall ipv4 name LAN-to-MGMT rule 110 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 110 description 'AD DS - Kerberos'
set firewall ipv4 name LAN-to-MGMT rule 110 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 110 destination port '88'
set firewall ipv4 name LAN-to-MGMT rule 110 protocol 'tcp_udp'
set firewall ipv4 name LAN-to-MGMT rule 120 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 120 description 'AD DS - Kerberos password change'
set firewall ipv4 name LAN-to-MGMT rule 120 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 120 destination port '464'
set firewall ipv4 name LAN-to-MGMT rule 120 protocol 'tcp_udp'
set firewall ipv4 name LAN-to-MGMT rule 130 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 130 description 'AD DS - LDAP'
set firewall ipv4 name LAN-to-MGMT rule 130 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 130 destination port '389'
set firewall ipv4 name LAN-to-MGMT rule 130 protocol 'tcp_udp'
set firewall ipv4 name LAN-to-MGMT rule 140 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 140 description 'AD DS - LDAPS'
set firewall ipv4 name LAN-to-MGMT rule 140 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 140 destination port '636'
set firewall ipv4 name LAN-to-MGMT rule 140 protocol 'tcp'
set firewall ipv4 name LAN-to-MGMT rule 150 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 150 description 'AD DS - Global Catalog'
set firewall ipv4 name LAN-to-MGMT rule 150 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 150 destination port '3268,3269'
set firewall ipv4 name LAN-to-MGMT rule 150 protocol 'tcp'
set firewall ipv4 name LAN-to-MGMT rule 160 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 160 description 'AD DS - SMB'
set firewall ipv4 name LAN-to-MGMT rule 160 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 160 destination port '445'
set firewall ipv4 name LAN-to-MGMT rule 160 protocol 'tcp'
set firewall ipv4 name LAN-to-MGMT rule 170 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 170 description 'AD DS - RPC endpoint mapper'
set firewall ipv4 name LAN-to-MGMT rule 170 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 170 destination port '135'
set firewall ipv4 name LAN-to-MGMT rule 170 protocol 'tcp'
set firewall ipv4 name LAN-to-MGMT rule 180 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 180 description 'AD DS - RPC dynamic ports'
set firewall ipv4 name LAN-to-MGMT rule 180 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 180 destination port '49152-65535'
set firewall ipv4 name LAN-to-MGMT rule 180 protocol 'tcp'
```

# dhcp

new dhcp config

updated dns & domain info

```
option domain-name "grant.local";
option domain-name-servers 172.16.200.11;

default-lease-time 600;
max-lease-time 7200;

subnet 172.16.150.0 netmask 255.255.255.0 {
    range 172.16.150.100 172.16.150.150;
    option routers 172.16.150.2;
    option domain-name-servers 172.16.200.11;
}

ddns-update-style none;
```