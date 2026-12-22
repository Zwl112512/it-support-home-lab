# Lab 02 - Network Connectivity Troubleshooting

## 1. Objective

Perform structured network diagnostics using macOS command-line tools and investigate network behavior in a VPN-enabled environment.

## 2. Lab Environment

- Operating System: macOS
- Connection Type: Wi-Fi
- IP Configuration: DHCP
- VPN Status: Enabled

## 3. Diagnostic Procedures

| Command | Purpose |
|---|---|
| `networksetup -listallhardwareports` | Identify network interfaces |
| `ipconfig getifaddr en0` | Check IPv4 address |
| `route -n get default` | Inspect the default route |
| `networksetup -getinfo Wi-Fi` | Check network configuration |
| `ping -c 4 <gateway-ip>` | Test local gateway connectivity |
| `ping -c 4 1.1.1.1` | Test external IP connectivity |
| `nslookup google.com` | Test DNS resolution |
| `curl -I --max-time 15 https://www.google.com` | Test HTTPS connectivity |

## 4. Test Results

| Diagnostic Test | Result |
|---|---|
| Wi-Fi interface | en0 |
| IPv4 configuration | Private IPv4 address |
| Default route interface | utun7 |
| Local gateway packet loss | 0% |
| Local gateway average RTT | 14.424 ms |
| External IP packet loss | 0% |
| External IP average RTT | 250.002 ms |
| DNS query | Response received |
| HTTPS connectivity | HTTP/2 200 |

## 5. Findings and Analysis

- The Wi-Fi interface obtained its network configuration through DHCP.
- The default route pointed to a virtual tunnel interface while the VPN was enabled.
- Both local and external ICMP connectivity tests succeeded.
- External network
