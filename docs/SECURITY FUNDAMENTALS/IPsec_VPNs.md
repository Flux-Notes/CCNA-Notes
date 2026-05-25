# IPSEC VPNS

## What is a VPN and why IPsec is used
- A VPN (Virtual Private Network) creates an encrypted tunnel across an untrusted network.
- IPsec secures IP traffic with confidentiality, integrity, authentication, and anti-replay.
- Common uses: site-to-site connectivity between offices and secure remote access for users.

## Site-to-site VPN vs Remote access VPN
- **Site-to-site:** router or firewall to router or firewall. Connects two networks.
- **Remote access:** client to gateway. Connects individual users to a network.

## IPsec framework
- **IKE (Internet Key Exchange):** negotiates security parameters and keys.
- **Phase 1 (IKE SA):** builds a secure control channel between peers.
- **Phase 2 (IPsec SA):** negotiates the data plane protection for traffic.
- **ESP (Encapsulating Security Payload):** provides encryption and integrity (most common).
- **AH (Authentication Header):** provides integrity and authentication only, no encryption.
- **NAT-T:** encapsulates IPsec in UDP 4500 to traverse NAT devices.

## Tunnel mode vs Transport mode
- **Tunnel mode:** encrypts the entire original IP packet and adds a new IP header.
  - Used for most VPNs, especially site-to-site.
- **Transport mode:** encrypts only the payload; original IP header remains.
  - Used host-to-host, less common for VPN gateways.

## IKEv1 vs IKEv2 overview
- **IKEv1:** uses Main/Aggressive Mode (Phase 1) and Quick Mode (Phase 2).
- **IKEv2:** fewer message exchanges, more reliable, and supports MOBIKE.
- IKEv2 creates an **IKE SA** and one or more **CHILD SAs** for IPsec traffic.

## Cisco IOS example: site-to-site IPsec VPN
```
crypto isakmp policy 10
 encr aes 256
 hash sha
 authentication pre-share
 group 14
 lifetime 86400
!
crypto isakmp key MySharedKey address 203.0.113.2
!
crypto ipsec transform-set TS esp-aes 256 esp-sha-hmac
 mode tunnel
!
access-list 110 permit ip 10.1.0.0 0.0.255.255 10.2.0.0 0.0.255.255
!
crypto map CMAP 10 ipsec-isakmp
 set peer 203.0.113.2
 set transform-set TS
 match address 110
!
interface GigabitEthernet0/0
 crypto map CMAP
```

## Key terms to know
- **SA (Security Association):** agreement on security parameters (algorithms, keys, lifetime).
- **SPI (Security Parameter Index):** identifier for an IPsec SA.
- **Transform set:** defines ESP/AH algorithms (encryption and integrity).
- **Crypto map:** binds peer, transform set, and traffic selectors to an interface.
