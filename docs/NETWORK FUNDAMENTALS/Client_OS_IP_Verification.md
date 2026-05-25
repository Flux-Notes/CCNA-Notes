# CLIENT OS IP VERIFICATION

## Windows IP verification
- **ipconfig**: shows basic IPv4/IPv6 address, subnet mask, and default gateway.
- **ipconfig /all**: shows detailed information (DNS servers, DHCP lease, MAC address).

**Common outputs**
- **IPv4 Address**: host IP on the subnet.
- **Subnet Mask**: defines network/host boundary.
- **Default Gateway**: router used to reach other networks.
- **DNS Servers**: name resolution servers.

## macOS IP verification
- **ifconfig**: shows interfaces and IP addresses.
- **System Settings** > **Network**: GUI view of IP, DNS, and gateway.

## Linux IP verification
- **ip a**: shows interfaces and IP addresses.
- **ip route**: shows the routing table and default gateway.
- **nmcli dev show**: NetworkManager summary including DNS and gateway.

## Testing connectivity
- **ping**: verifies reachability and latency.
  - `ping 8.8.8.8`
- **traceroute** (macOS/Linux) / **tracert** (Windows): shows path and hops.
  - `traceroute 8.8.8.8`
  - `tracert 8.8.8.8`

## How to interpret results
- **Successful ping**: ICMP echo replies confirm reachability.
- **High latency or loss**: indicates congestion, distance, or errors.
- **Traceroute timeouts**: some routers block ICMP; not always a failure.
- **No default gateway**: host can only reach local subnet.

## CCNA exam tips
- Know the commands and what outputs represent on each OS.
- Verify IP, mask, and gateway first when troubleshooting.
- Use ping for basic reachability, traceroute for path issues.
