# WireShark-CheatCode

Useful Wireshark Filters:

General Traffic:

```wireshark
ip
tcp
udp
icmp
arp
dns
http
tls
```

Find Only Requests:

```wireshark
http.request
dns.flags.response == 0
```

Find Errors:

```wireshark
tcp.analysis.retransmission
tcp.analysis.lost_segment
icmp.type == 3
```

Filter By IP:

```wireshark
ip.addr == 192.168.0.130
ip.src == 192.168.0.130
ip.dst == 8.8.8.8
```

Filter By Port:

```wireshark
tcp.port == 80
udp.port == 53
tcp.dstport == 443
```

Find Credentials:

```wireshark
http contains "password"
http contains "login"
ftp.request.command == "USER"
ftp.request.command == "PASS"
```

Find DNS Queries:

```wireshark
dns.qry.name contains "google"
dns
```

Find HTTP Methods:

```wireshark
http.request.method == "POST"
http.request.method == "GET"
```

Find File Downloads:

```wireshark
http contains ".exe"
http contains ".zip"
```

Find Large Packets:

```wireshark
frame.len > 1000
```

Find SYN Scans / Recon:

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Find Failed Connections:

```wireshark
tcp.flags.reset == 1
```

Find TLS SNI Hostnames:

```wireshark
tls.handshake.extensions_server_name
```

Find Specific Domains:

```wireshark
tls.handshake.extensions_server_name contains "github"
```

Find Local Network Discovery:

```wireshark
mdns
ssdp
nbns
llmnr
```

Find Broadcast/Multicast:

```wireshark
eth.dst == ff:ff:ff:ff:ff:ff
ip.dst == 224.0.0.251
```

Find Suspicious Encodings:

```wireshark
frame contains "base64"
data-text-lines contains "cmd"
```

Find Beaconing:

```wireshark
tcp.time_delta < 1
```

Extract Only One TCP Stream:

```wireshark
tcp.stream eq 0
```

Find User Agents:

```wireshark
http.user_agent
```

Find Cleartext Authentication:

```wireshark
http.authorization
```

Detect SMB Activity:

```wireshark
smb || smb2
```

Find RDP:

```wireshark
tcp.port == 3389
```

Find SSH:

```wireshark
tcp.port == 22
```

Find Telnet:

```wireshark
tcp.port == 23
```

Find FTP:

```wireshark
ftp
```

Find Possible Malware C2:

```wireshark
dns.qry.name contains ".xyz"
tcp.port == 4444
```

Find All Traffic From One MAC:

```wireshark
eth.addr == 00:11:22:33:44:55
```

Coloring Rule Useful Filters:

```wireshark
tcp.flags.reset == 1
tcp.analysis.retransmission
http.request.method == "POST"
dns.flags.response == 0
```
