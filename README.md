


---

1. Introduction to DNS

Definition: DNS (Domain Name System) translates human-readable domain names (e.g., www.example.com) into IP addresses (e.g., 93.184.216.34 IPv4, 2606:2800::1 IPv6).

Purpose: Users don’t need to memorize IPs; DNS provides a seamless name-resolution layer for Internet communication.


1.1 Historical Background

Before DNS: HOSTS.TXT file manually distributed on ARPANET.

DNS invented: 1983, RFC 882 & 883 (Paul Mockapetris).

Current standard: RFC 1034 & RFC 1035 (1987).


1.2 Core Characteristics

Distributed: No single server; info spread across millions worldwide.

Hierarchical: Tree-like structure (root → TLD → 2nd level → subdomain).

Scalable: Handles billions of queries daily.

Fault-Tolerant: Redundant servers ensure high availability.

Delegated: Domain owners manage their own zones.

Protocol-Neutral: Works over UDP/TCP (53) and supports IPv4/IPv6.


1.3 DNS in the Internet Ecosystem

Used in browsing, email, APIs, streaming.

Cached queries: 20–120 ms; full hierarchy lookup: 500+ ms.

Key stats (2024):

350+ million registered domains

1 trillion DNS queries/day

13 logical root servers, 1,800+ anycasted physical instances




---

2. DNS Architecture Flow

Stepwise resolution process (Recursive DNS):

1. Client → Recursive Resolver: OS stub sends query.


2. Resolver → Root Server: Resolver lacks cache; queries root.


3. Root → TLD Referral: Root gives TLD NS addresses.


4. Resolver → TLD Server: Queries TLD for domain’s authoritative servers.


5. TLD → Auth Referral: Referral to authoritative nameserver.


6. Authoritative Response: Final answer returned & cached by resolver.


7. Resolver → Client: Client receives IP and initiates connection.




---

3. DNS Hierarchy & Components

3.1 DNS Namespace Tree

Level	Example	Description

Root	.	Top of hierarchy, invisible in URLs
gTLD	.com, .org	Generic top-level domains
ccTLD	.uk, .in	Country code TLDs
New gTLD	.app, .cloud	Post-2012 ICANN expansion
2nd Level Domain	example.com	Registered by organization/individual
Subdomain	www.example.com	Domain owner-defined subdivision
FQDN	www.example.com.	Complete path from host → root


3.2 DNS Server Types

Root Servers: 13 addresses (A–M), anycasted globally.

TLD Servers: Authoritative for TLDs (.com, .net).

Authoritative Servers: Store zone data (primary & secondary).

Recursive Resolvers: Query hierarchy, cache results (ISP, Google DNS 8.8.8.8).

Stub Resolvers: Minimal client; forwards queries to recursive resolver.



---

4. DNS Resolution Process

Steps for www.example.com:

1. Local cache check


2. Hosts file check


3. Stub resolver → recursive resolver


4. Resolver cache check


5. Root query → root referral → TLD → authoritative server


6. Answer cached → delivered to client



Negative caching: NXDOMAIN / missing records cached per SOA TTL.

Response codes: NOERROR, NXDOMAIN, SERVFAIL, REFUSED, etc.



---

5. DNS Record Types

Type	Purpose	Example

A	IPv4 address	example.com. IN A 93.184.216.34
AAAA	IPv6 address	example.com. IN AAAA 2606:2800::1
CNAME	Alias	www.example.com. CNAME example.com.
MX	Mail server	example.com. MX 10 mail.example.com.
NS	Name server delegation	example.com. NS ns1.example.com.
TXT	Text/SPF/DKIM	example.com. TXT "v=spf1 include:..."
PTR	Reverse DNS	34.216.184.93.in-addr.arpa. PTR example.com.
SOA	Zone authority	Serial, refresh, retry, expire, minimum TTL
SRV	Service locator	_sip._tcp.example.com. SRV 10 5 5060 sip.example.com.
CAA	TLS certificate restrictions	example.com. CAA 0 issue "letsencrypt.org"
DNSSEC (DNSKEY, DS, RRSIG)	Zone authentication	Cryptographic verification of zone data


Zone file format: <name> <TTL> <class> <type> <rdata>

$ORIGIN sets default domain

$TTL sets default TTL



---

6. DNS Query Types

Recursive: Resolver does all lookups for client

Iterative: Server responds with best info / referral

Reverse: PTR mapping IP → hostname

DNS Message Format: Header, Question, Answer, Authority, Additional sections


Transport: UDP 53 (default), TCP 53 (large response), DoT 853, DoH 443, DoQ 853


---

7. DNS Zones & Zone Transfer

Zone: Administrative portion of DNS namespace

Primary vs Secondary: Primary writable, secondary read-only copies via zone transfer

Zone transfer types: AXFR (full), IXFR (incremental), NOTIFY (proactive update)

Split-Horizon DNS: Different answers for internal/external users



---

8. DNS Caching & TTL

TTL: Dictates caching duration; balance between freshness & performance

Short: 60–300s (dynamic records)

Medium: 3600s (A/AAAA)

Long: 86400s (NS, MX)


Cache tiers: Browser → OS → Recursive resolver → Authoritative negative cache

Cache poisoning mitigation: DNSSEC, port randomization, 0x20 encoding, RRL

EDNS: Extends DNS for large payloads & DNSSEC



---

9. DNS Security

DNSSEC: Authenticates responses, chain of trust from root → zone

DoT / DoH: Encrypts queries, prevents MITM / eavesdropping

Common attacks & mitigation:

Cache poisoning → DNSSEC

DDoS amplification → RRL, BCP38

NXDOMAIN floods → negative caching, rate limiting

Hijacking → DNSSEC, DoH/DoT




---

10. Performance & Optimization

Anycast routing: Servers announced globally for low latency & DDoS mitigation

TTL tuning: Pre-change: reduce TTL, Post-change: restore TTL

Prefetching / Pre-resolution: Browsers & CDNs pre-resolve names for faster access



---

11. DNS Troubleshooting

Common commands:

dig example.com A – query A record

dig +trace example.com – full resolution trace

dig @8.8.8.8 example.com – query specific resolver

nslookup example.com – simple lookup

host -a example.com – all records

dig -x IP – reverse lookup

dig example.com DNSKEY +dnssec – verify DNSSEC




---

12. Best Practices

Minimum two geographically diverse authoritative servers

Enable DNSSEC and validate responses

Use DoT/DoH for privacy

Optimize TTL (3600s normal, 300s pre-change)

Implement RRL for DDoS mitigation

Monitor query patterns for anomalies

Split-horizon DNS for internal/external separation

Audit zone files, remove stale records

Enable NOTIFY + IXFR for efficient zone sync

Regular DNSSEC signature verification

Use CAA to restrict TLS issuance

Implement DNS firewall / RPZ for malicious domain blocking



---

If you want, I can also draw a clean, visual DNS architecture diagram with all steps, server types, and caching hierarchy that matches your detailed text—perfect for assignments or presentations.

Do you want me to make that diagram?Here’s a structured and concise summary and breakdown of your DNS content for easier understanding and study, keeping all the technical depth intact:


---

1. Introduction to DNS

Definition: DNS (Domain Name System) translates human-readable domain names (e.g., www.example.com) into IP addresses (e.g., 93.184.216.34 IPv4, 2606:2800::1 IPv6).

Purpose: Users don’t need to memorize IPs; DNS provides a seamless name-resolution layer for Internet communication.


1.1 Historical Background

Before DNS: HOSTS.TXT file manually distributed on ARPANET.

DNS invented: 1983, RFC 882 & 883 (Paul Mockapetris).

Current standard: RFC 1034 & RFC 1035 (1987).


1.2 Core Characteristics

Distributed: No single server; info spread across millions worldwide.

Hierarchical: Tree-like structure (root → TLD → 2nd level → subdomain).

Scalable: Handles billions of queries daily.

Fault-Tolerant: Redundant servers ensure high availability.

Delegated: Domain owners manage their own zones.

Protocol-Neutral: Works over UDP/TCP (53) and supports IPv4/IPv6.


1.3 DNS in the Internet Ecosystem

Used in browsing, email, APIs, streaming.

Cached queries: 20–120 ms; full hierarchy lookup: 500+ ms.

Key stats (2024):

350+ million registered domains

1 trillion DNS queries/day

13 logical root servers, 1,800+ anycasted physical instances




---

2. DNS Architecture Flow

Stepwise resolution process (Recursive DNS):

1. Client → Recursive Resolver: OS stub sends query.


2. Resolver → Root Server: Resolver lacks cache; queries root.


3. Root → TLD Referral: Root gives TLD NS addresses.


4. Resolver → TLD Server: Queries TLD for domain’s authoritative servers.


5. TLD → Auth Referral: Referral to authoritative nameserver.


6. Authoritative Response: Final answer returned & cached by resolver.


7. Resolver → Client: Client receives IP and initiates connection.




---

3. DNS Hierarchy & Components

3.1 DNS Namespace Tree

Level	Example	Description

Root	.	Top of hierarchy, invisible in URLs
gTLD	.com, .org	Generic top-level domains
ccTLD	.uk, .in	Country code TLDs
New gTLD	.app, .cloud	Post-2012 ICANN expansion
2nd Level Domain	example.com	Registered by organization/individual
Subdomain	www.example.com	Domain owner-defined subdivision
FQDN	www.example.com.	Complete path from host → root


3.2 DNS Server Types

Root Servers: 13 addresses (A–M), anycasted globally.

TLD Servers: Authoritative for TLDs (.com, .net).

Authoritative Servers: Store zone data (primary & secondary).

Recursive Resolvers: Query hierarchy, cache results (ISP, Google DNS 8.8.8.8).

Stub Resolvers: Minimal client; forwards queries to recursive resolver.



---

4. DNS Resolution Process

Steps for www.example.com:

1. Local cache check


2. Hosts file check


3. Stub resolver → recursive resolver


4. Resolver cache check


5. Root query → root referral → TLD → authoritative server


6. Answer cached → delivered to client



Negative caching: NXDOMAIN / missing records cached per SOA TTL.

Response codes: NOERROR, NXDOMAIN, SERVFAIL, REFUSED, etc.



---

5. DNS Record Types

Type	Purpose	Example

A	IPv4 address	example.com. IN A 93.184.216.34
AAAA	IPv6 address	example.com. IN AAAA 2606:2800::1
CNAME	Alias	www.example.com. CNAME example.com.
MX	Mail server	example.com. MX 10 mail.example.com.
NS	Name server delegation	example.com. NS ns1.example.com.
TXT	Text/SPF/DKIM	example.com. TXT "v=spf1 include:..."
PTR	Reverse DNS	34.216.184.93.in-addr.arpa. PTR example.com.
SOA	Zone authority	Serial, refresh, retry, expire, minimum TTL
SRV	Service locator	_sip._tcp.example.com. SRV 10 5 5060 sip.example.com.
CAA	TLS certificate restrictions	example.com. CAA 0 issue "letsencrypt.org"
DNSSEC (DNSKEY, DS, RRSIG)	Zone authentication	Cryptographic verification of zone data


Zone file format: <name> <TTL> <class> <type> <rdata>

$ORIGIN sets default domain

$TTL sets default TTL



---

6. DNS Query Types

Recursive: Resolver does all lookups for client

Iterative: Server responds with best info / referral

Reverse: PTR mapping IP → hostname

DNS Message Format: Header, Question, Answer, Authority, Additional sections


Transport: UDP 53 (default), TCP 53 (large response), DoT 853, DoH 443, DoQ 853


---

7. DNS Zones & Zone Transfer

Zone: Administrative portion of DNS namespace

Primary vs Secondary: Primary writable, secondary read-only copies via zone transfer

Zone transfer types: AXFR (full), IXFR (incremental), NOTIFY (proactive update)

Split-Horizon DNS: Different answers for internal/external users



---

8. DNS Caching & TTL

TTL: Dictates caching duration; balance between freshness & performance

Short: 60–300s (dynamic records)

Medium: 3600s (A/AAAA)

Long: 86400s (NS, MX)


Cache tiers: Browser → OS → Recursive resolver → Authoritative negative cache

Cache poisoning mitigation: DNSSEC, port randomization, 0x20 encoding, RRL

EDNS: Extends DNS for large payloads & DNSSEC



---

9. DNS Security

DNSSEC: Authenticates responses, chain of trust from root → zone

DoT / DoH: Encrypts queries, prevents MITM / eavesdropping

Common attacks & mitigation:

Cache poisoning → DNSSEC

DDoS amplification → RRL, BCP38

NXDOMAIN floods → negative caching, rate limiting

Hijacking → DNSSEC, DoH/DoT




---

10. Performance & Optimization

Anycast routing: Servers announced globally for low latency & DDoS mitigation

TTL tuning: Pre-change: reduce TTL, Post-change: restore TTL

Prefetching / Pre-resolution: Browsers & CDNs pre-resolve names for faster access



---

11. DNS Troubleshooting

Common commands:

dig example.com A – query A record

dig +trace example.com – full resolution trace

dig @8.8.8.8 example.com – query specific resolver

nslookup example.com – simple lookup

host -a example.com – all records

dig -x IP – reverse lookup

dig example.com DNSKEY +dnssec – verify DNSSEC




---

12. Best Practices

Minimum two geographically diverse authoritative servers

Enable DNSSEC and validate responses

Use DoT/DoH for privacy

Optimize TTL (3600s normal, 300s pre-change)

Implement RRL for DDoS mitigation

Monitor query patterns for anomalies

Split-horizon DNS for internal/external separation

Audit zone files, remove stale records

Enable NOTIFY + IXFR for efficient zone sync

Regular DNSSEC signature verification

Use CAA to restrict TLS issuance

Implement DNS firewall / RPZ for malicious domain blocking

---
