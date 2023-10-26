# Iterative vs recursive

https://gaia.cs.umass.edu/kurose_ross/interactive/dns_query.php

# Dig online

https://www.digwebinterface.com/?hostnames=ankanbasu.com&type=&showcommand=on&colorize=on&stats=on&trace=on&ns=resolver&useresolver=8.8.4.4&nameservers=

# MSFT Learning

https://learn.microsoft.com/en-us/training/modules/implement-windows-server-dns/
Public hostname: must be registered with the Internet Corporation for Assigned Names and Numbers (ICANN) or other internet naming registration authorities that can delegate (sell) unique names.

## NSLOOKUP Commands

https://phoenixnap.com/kb/nslookup-command

## DIG commands:

* dig google.com
* dig google.com -trace
* Check delegated name server: dig google.com ns

## Authoritative vs recursive DNS servers

* An authoritative DNS server hosts DNS zones. It answers DNS queries for records in those zones only.
* A recursive DNS server doesn't host DNS zones. It answers all DNS queries by calling authoritative DNS servers to gather the data it needs.

## Excellent diagram to show DNS resolution

https://learn.microsoft.com/en-us/training/modules/name-resolution-issues/3-public-domain-name-system

![](https://github.com/Justin-Boyd/Microsoft-Security-Class/blob/main/DNS%20Resolution.png)

## DNA Cache in windows

show contents of the DNS resolver cache

    ipconfig /displaydns
    ipconfig /flushdns

    Clear-DnsClientCache
    Get-DnsClientCache

    Resolve-DnsName

# DNS

* Domain name system -> domain name to IP
* Reverse DNS --> IP to DNS
* Application layer protocol, run on top of the application layer protocol

# You want to access cloudsecurity.com

```mermaid
graph TD;
    YourLaptop-->ISP;
    ISP-->Internet;
    Internet-->Router-1;
    Router-1-->More-Internet;
    More-Internet-->Router-n;
    Router-n-->cloudsecurity.com;
```

# Where do you find the IP address of the destination server?

![](https://github.com/Justin-Boyd/Microsoft-Security-Class/blob/main/DNS%20-%201.jpg)

# DNS System Architecture

* DNS system is a group of DNS servers
* GLOBAL DNS servers are redundant and distributed globally
* GLOBAL DNS servers are managed by a central authority
* GLOBAL DNS servers managed by the central authority works at two different levels
* --> Root level : ROOT DNS servers
* --> TOP Level : Top Level DNS servers (TLDs)

# ROOT DNS servers and High Redundancy

https://www.google.com/maps/d/u/0/viewer?ie=UTF8&hl=en&msa=0&ll=11.424429000000009%2C26.17806300000001&spn=142.883537%2C288.632813&z=2&om=1&mid=1LcHEpzl-7RzziWzDa4h3BxJcbEo

![](https://github.com/Justin-Boyd/Microsoft-Security-Class/blob/main/ROOT%20DNS%20Servers.JPG)

* Whenever we want to go out to the internet one of the servers must be queried.
* One DNS root server is not enough to server millions and billions of queries
* TLDs are also replicated all over the globe

# DNS Hierarchical System

* parent DNS server ONLY knows how to get to the direct children

![](https://github.com/Justin-Boyd/Microsoft-Security-Class/blob/main/Domain%20Tree.jpg)

# How do you host a website then "cloudsecurity.com?

* register the domain to TLD "com"
* request central authority to register an entry to "com" DNS database.
* make a payment and they will register the name and an IP

# Domain name

* Must be constructed systematically maintaining DNS hierarchy
* assume a . (dot) at the end of all domain names

# FQDN

* hostname + domainname
* mail.sale.amazon.com
* hostname = main
* DNS = sale.amazon.com

# TLD Server classification

* edu
* com (>90%) *** arpa: USED for Reversed DNS**
* org (usually non profit)
* net

# DNS Mechanism

* Recursive Method
* Iterative Method
* Reverse Lookup DNS Query

## DNS Query Delegation

* Query delegation
* Referral answer
* Definite answer

# Authoritative DNS

.com DNS is authoritative for .cnn.com; .google.com etc.

# First hop DNS server

* configure manually or statistically
* computer will go the the FH DNS server to resolve hostname to IP
* FH DNS server may know the address or it will query its root server for the resolution *** FH DNS server is also called the DNS resolver!**
* FH HDNS server (DNS resolver) also caches recently accessed sites.
* FH DNS servers also know the IP addresses of the root DNS server

![](https://github.com/Justin-Boyd/Microsoft-Security-Class/blob/main/First%20Hop%20DNS%20Server.JPG)

# Recursive DNS Query

* responsibility of the DNS resolver to get the definite response

# Iterative DNS query

* Host machine generates the Iterative DNS query
* DNS Query packet is set with a Iterative flag; such that DNS resolver is not responsible for recursively find the DNS/IP mapping.
* DNS resolver simply sends a referral back to the host machine

# DNS Zone

* A DNS zone is the specific portion of a DNS namespace (such as securitybond.com) that's hosted on a DNS server.
* contain resource records
* the DNS server that's authoritative for resolving [www.securitybond.com](http://www.securitybond.com/) to an IP address would contain the securitybond.com zone.
* DNS zone content can be stored in a file or in the AD DS database

## Forward lookup zone

* host(A) record
* if domain name for AD DS is www.securitybond.com, there also will be a www.securitybond.com DNS zone
* we should not make resource records in a AD DS DNS zone publicly available
* If we need name resolution for a zone to internet users, we should host the zone on a Windows server that's accessible on the internet, preferably on a DMZ subnet.

## Reverse lookup zone

* Reverse lookup zones are used only for resolving an IP address to a domain name.
* The zone name for reverse lookup zones ends with in-addr.arpa
* Example -> 10.16.30.0/24 reverse lookup zone will be 30.16.10.in-addr.arpa

## Primary Zone vs secondary zone

* within a DNS server, we must specify a DNS zone as primary or secondary.,
* Only the primary DNS zone is writable. To create, edit, or delete resource records, we must use the primary zone.
* Secondary zone is a read-only copy of a primary zone and can not be edited.
* Most Windows-based DNS servers use Active Directory-integrated zones instead of storing zone data in a file.

# DIG example

    └─$ dig @a.gtld-servers.net. a www.ankanbasu.com +norec

    ; <<>> DiG 9.18.1-1-Debian <<>> @a.gtld-servers.net. a www.ankanbasu.com +norec
    ; (2 servers found)
    ;; global options: +cmd
    ;; Got answer:
    ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 32000
    ;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 4, ADDITIONAL: 3

    ;; OPT PSEUDOSECTION:
    ; EDNS: version: 0, flags:; udp: 4096
    ;; QUESTION SECTION:
                                                   ;www.ankanbasu.com.             IN      A

    ;; AUTHORITY SECTION:
    ankanbasu.com.          172800  IN      NS      ns1092.ui-dns.de.
    ankanbasu.com.          172800  IN      NS      ns1092.ui-dns.biz.
    ankanbasu.com.          172800  IN      NS      ns1092.ui-dns.org.
    ankanbasu.com.          172800  IN      NS      ns1092.ui-dns.com.

    ;; ADDITIONAL SECTION:
    ns1092.ui-dns.com.      172800  IN      AAAA    2001:8d8:fe:53:0:d9a0:525c:100
    ns1092.ui-dns.com.      172800  IN      A       217.160.82.92

    ;; Query time: 44 msec
    ;; SERVER: 192.5.6.30#53(a.gtld-servers.net.) (UDP)
    ;; WHEN: Sat May 27 21:16:19 EDT 2023
    ;; MSG SIZE  rcvd: 210

                                                                                                                                                                                                                  
    ┌──(student㉿kalinew)-[~]
    └─$ dig @a.root-servers.net. a www.ankanbasu.com +norec

    ; <<>> DiG 9.18.1-1-Debian <<>> @a.root-servers.net. a www.ankanbasu.com +norec
    ; (2 servers found)
    ;; global options: +cmd
    ;; Got answer:
    ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 5293
    ;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 13, ADDITIONAL: 27

    ;; OPT PSEUDOSECTION:
    ; EDNS: version: 0, flags:; udp: 4096
    ;; QUESTION SECTION:
    ;www.ankanbasu.com.             IN      A

    ;; AUTHORITY SECTION:
    com.                    172800  IN      NS      e.gtld-servers.net.
    com.                    172800  IN      NS      b.gtld-servers.net.
    com.                    172800  IN      NS      j.gtld-servers.net.
    com.                    172800  IN      NS      m.gtld-servers.net.
    com.                    172800  IN      NS      i.gtld-servers.net.
    com.                    172800  IN      NS      f.gtld-servers.net.
    com.                    172800  IN      NS      a.gtld-servers.net.
    com.                    172800  IN      NS      g.gtld-servers.net.
    com.                    172800  IN      NS      h.gtld-servers.net.
    com.                    172800  IN      NS      l.gtld-servers.net.
    com.                    172800  IN      NS      k.gtld-servers.net.
    com.                    172800  IN      NS      c.gtld-servers.net.
    com.                    172800  IN      NS      d.gtld-servers.net.

    ;; ADDITIONAL SECTION:
    e.gtld-servers.net.     172800  IN      A       192.12.94.30
    e.gtld-servers.net.     172800  IN      AAAA    2001:502:1ca1::30
    b.gtld-servers.net.     172800  IN      A       192.33.14.30
    b.gtld-servers.net.     172800  IN      AAAA    2001:503:231d::2:30
    j.gtld-servers.net.     172800  IN      A       192.48.79.30
    j.gtld-servers.net.     172800  IN      AAAA    2001:502:7094::30
    m.gtld-servers.net.     172800  IN      A       192.55.83.30
    m.gtld-servers.net.     172800  IN      AAAA    2001:501:b1f9::30
    i.gtld-servers.net.     172800  IN      A       192.43.172.30
    i.gtld-servers.net.     172800  IN      AAAA    2001:503:39c1::30
    f.gtld-servers.net.     172800  IN      A       192.35.51.30
    f.gtld-servers.net.     172800  IN      AAAA    2001:503:d414::30
    a.gtld-servers.net.     172800  IN      A       192.5.6.30
    a.gtld-servers.net.     172800  IN      AAAA    2001:503:a83e::2:30
    g.gtld-servers.net.     172800  IN      A       192.42.93.30
    g.gtld-servers.net.     172800  IN      AAAA    2001:503:eea3::30
    h.gtld-servers.net.     172800  IN      A       192.54.112.30
    h.gtld-servers.net.     172800  IN      AAAA    2001:502:8cc::30
    l.gtld-servers.net.     172800  IN      A       192.41.162.30
    l.gtld-servers.net.     172800  IN      AAAA    2001:500:d937::30
    k.gtld-servers.net.     172800  IN      A       192.52.178.30
    k.gtld-servers.net.     172800  IN      AAAA    2001:503:d2d::30
    c.gtld-servers.net.     172800  IN      A       192.26.92.30
    c.gtld-servers.net.     172800  IN      AAAA    2001:503:83eb::30
    d.gtld-servers.net.     172800  IN      A       192.31.80.30
    d.gtld-servers.net.     172800  IN      AAAA    2001:500:856e::30

    ;; Query time: 28 msec
    ;; SERVER: 198.41.0.4#53(a.root-servers.net.) (UDP)
    ;; WHEN: Sat May 27 21:16:29 EDT 2023
    ;; MSG SIZE  rcvd: 842



    └─$ dig @a.gtld-servers.net. a www.ankanbasu.com +norec

    ; <<>> DiG 9.18.1-1-Debian <<>> @a.gtld-servers.net. a www.ankanbasu.com +norec
    ; (2 servers found)
    ;; global options: +cmd
    ;; Got answer:
    ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 35544
    ;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 4, ADDITIONAL: 3

    ;; OPT PSEUDOSECTION:
    ; EDNS: version: 0, flags:; udp: 4096
    ;; QUESTION SECTION:
    ;www.ankanbasu.com.             IN      A

    ;; AUTHORITY SECTION:
    ankanbasu.com.          172800  IN      NS      ns1092.ui-dns.de.
    ankanbasu.com.          172800  IN      NS      ns1092.ui-dns.biz.
    ankanbasu.com.          172800  IN      NS      ns1092.ui-dns.org.
    ankanbasu.com.          172800  IN      NS      ns1092.ui-dns.com.

    ;; ADDITIONAL SECTION:
    ns1092.ui-dns.com.      172800  IN      AAAA    2001:8d8:fe:53:0:d9a0:525c:100
    ns1092.ui-dns.com.      172800  IN      A       217.160.82.92

    ;; Query time: 28 msec
    ;; SERVER: 192.5.6.30#53(a.gtld-servers.net.) (UDP)
    ;; WHEN: Sat May 27 21:17:24 EDT 2023
    ;; MSG SIZE  rcvd: 210



    └─$ dig @ns1092.ui-dns.com. a www.ankanbasu.com +norec

    ; <<>> DiG 9.18.1-1-Debian <<>> @ns1092.ui-dns.com. a www.ankanbasu.com +norec
    ; (2 servers found)
    ;; global options: +cmd
    ;; Got answer:
    ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 61769
    ;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

    ;; OPT PSEUDOSECTION:
    ; EDNS: version: 0, flags:; udp: 1220
    ;; QUESTION SECTION:
    ;www.ankanbasu.com.             IN      A

    ;; ANSWER SECTION:
    www.ankanbasu.com.      3600    IN      A       74.208.236.63

    ;; Query time: 48 msec
    ;; SERVER: 217.160.82.92#53(ns1092.ui-dns.com.) (UDP)
    ;; WHEN: Sat May 27 21:19:20 EDT 2023
    ;; MSG SIZE  rcvd: 62

# DNS Security

## DANE

* prevents MITM attack
* https://learn.microsoft.com/en-us/microsoft-365/compliance/how-smtp-dane-works?view=o365-worldwide https://www.infoblox.com/dns-security-resource-center/dns-security-faq/what-is-dane/

## DNS Cache locking

1. default TTL=24 hours
1. https://phoenixnap.com/kb/dns-best-practices-security

## DNS Socket Pool

* https://www.serveracademy.com/courses/installing-and-configuring-domain-name-system-dns/configuring-dns-socket-pools/

## Response Rate Limiting

* Prevent DDoS attack.