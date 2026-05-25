# AAA, TACACS+, AND RADIUS

## What is AAA and why it matters
- AAA stands for Authentication, Authorization, and Accounting.
- Authentication verifies identity (username/password, keys, tokens).
- Authorization defines what an authenticated user is allowed to do (commands, services, privilege levels).
- Accounting records who did what and when for auditing, troubleshooting, and compliance.
- Centralized AAA improves consistency, security, and visibility across devices.

## TACACS+ vs RADIUS
- Both are client/server protocols that let network devices query centralized AAA servers.
- TACACS+ (Cisco originally) is commonly used for device administration.
- RADIUS (open standard) is commonly used for network access (802.1X, VPN, WLAN).

**Key protocol points**
- TACACS+ uses TCP port 49 and encrypts the entire payload.
- RADIUS uses UDP ports 1812 (auth) and 1813 (accounting). Legacy ports are 1645/1646.
- RADIUS encrypts only the password field; other attributes are in cleartext inside UDP.
- TACACS+ separates authentication, authorization, and accounting.
- RADIUS combines authentication and authorization in a single exchange.

## AAA on Cisco IOS
- `aaa new-model` enables AAA on Cisco IOS.
- Create local users for fallback access.
- Define AAA server objects and server groups.
- Apply AAA method lists to console and VTY lines (or to 802.1X interfaces).

## Local vs server-based authentication
- **Local authentication:** users stored on the device. Simple but not scalable.
- **Server-based authentication:** centralized policies, consistent access control, and better logging.
- Best practice: use server-based AAA with a local fallback in case the server is unreachable.

## Cisco IOS example: TACACS+
```
aaa new-model
username admin secret 5 $1$example$hash
!
tacacs server TAC1
 address ipv4 10.10.10.10
 key MySharedKey
!
aaa group server tacacs+ TACACS-GRP
 server name TAC1
!
aaa authentication login default group TACACS-GRP local
aaa authorization exec default group TACACS-GRP local
aaa accounting exec default start-stop group TACACS-GRP
!
line vty 0 4
 login authentication default
 transport input ssh
```

## Cisco IOS example: RADIUS
```
aaa new-model
username admin secret 5 $1$example$hash
!
radius server RAD1
 address ipv4 10.20.20.20 auth-port 1812 acct-port 1813
 key MySharedKey
!
aaa group server radius RADIUS-GRP
 server name RAD1
!
aaa authentication login default group RADIUS-GRP local
aaa authorization exec default group RADIUS-GRP local
aaa accounting exec default start-stop group RADIUS-GRP
!
line vty 0 4
 login authentication default
 transport input ssh
```

## TACACS+ vs RADIUS comparison
| Feature | TACACS+ | RADIUS |
| --- | --- | --- |
| Transport | TCP | UDP |
| Default ports | 49 | 1812/1813 (legacy 1645/1646) |
| Payload encryption | Entire payload | Password only |
| AAA separation | Separate AuthN/AuthZ/Accounting | AuthN/AuthZ combined |
| Primary use case | Device administration | Network access (802.1X, VPN, WLAN) |
| Command authorization | Yes, granular | Limited |
