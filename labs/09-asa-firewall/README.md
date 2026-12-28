# Cisco ASA Firewall

This lab uses Cisco Packet Tracer to model two sites (Birzeit and Gaza) connected through routers and ASA firewalls. Each site has an internal network and a DMZ for servers.

## Configuration reviewed

The following notes describe the running configuration of the Birzeit-side ASA.

| Interface | Zone | Security level | Lab IP address |
| --- | --- | --- | --- |
| GigabitEthernet1/1 | Inside | 100 | 172.17.3.1/24 |
| GigabitEthernet1/2 | DMZ | 50 | 172.16.3.1/24 |
| GigabitEthernet1/3 | Outside | 0 | 203.113.3.1/24 |

- Static NAT maps the DMZ web and DNS servers to separate outside addresses.
- Dynamic PAT allows the internal subnet to share the outside interface address.
- An inbound ACL on the outside interface permits HTTP to the web server and UDP DNS to the DNS server.
- A default route points to the neighboring router at 203.113.3.2.
- The applied global inspection policy includes DNS, FTP, HTTP, ICMP and TFTP.

The main idea is to separate public-facing services from the internal network and control which traffic is allowed in.

## Review status

These notes are based on the topology and one ASA running configuration. End-to-end connectivity and the second ASA configuration have not been independently verified. Passwords are omitted from these notes.
