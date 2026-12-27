# Site-to-Site IPsec VPN

An encrypted link between two offices across an ISP router that can't be trusted. Built on three Cisco routers in GNS3 with AES-256, checked packet by packet in Wireshark, then broken in five ways to see exactly where each failure shows up.

By [Mohamed Anan](https://github.com/Lotr2) and Mikhael Khalil.

![Topology](images/topology.png)

| Device | Role | Addresses |
| --- | --- | --- |
| R1 | Headquarters router: IPsec and NAT | LAN 192.168.1.1/24, WAN 203.0.113.1/30 |
| R2 | ISP, knows nothing about the private networks | 203.0.113.2/30, 198.51.100.1/30, test server 209.165.200.225 |
| R3 | Branch router: IPsec | LAN 192.168.3.1/24, WAN 198.51.100.2/30 |
| PC1, PC2 | Headquarters and branch hosts | 192.168.1.10, 192.168.3.10 |

## What the ISP can see

**Without the VPN:** a Telnet login crosses the ISP link in clear text. Wireshark puts the username and password back together.

![Telnet password readable in Wireshark](images/before-password-readable.png)

**With the VPN:** the same login shows up as 57 ESP packets and no TCP at all. The ISP sees the two public addresses and packet sizes, but not the hosts, the protocol or the data.

![The same session, encrypted](images/after-only-esp.png)

## A fault we fixed: traffic silently dropped

All traffic to the branch stopped, although the configuration was correct. The access list counters showed R1 sending packets into the tunnel and R3 matching none of them.

R3 had restarted and lost its keys. R1 didn't know, so it kept encrypting with the old ones, and R3 dropped every packet without an error. Clearing the old security associations on R1 forced a new negotiation and traffic came back:

```
R1# clear crypto isakmp
R1# clear crypto sa
```

On a live network, dead peer detection (`crypto isakmp keepalive`) would catch this.

## Four misconfigurations, diagnosed from the logs

We changed one setting at a time on R3 and read the output of `debug crypto isakmp` and `debug crypto ipsec`.

| What was wrong | Where it fails | What the log says |
| --- | --- | --- |
| Different pre-shared key | Phase 1, messages 5 and 6 | [`PAYLOAD_MALFORMED`, then `Death by retransmission P1`](images/debug-wrong-key.png) |
| Different encryption and hash | Phase 1, first message | [`Encryption algorithm offered does not match policy!`](images/debug-policy-mismatch.png) |
| Different transform set | Phase 2 | [`transform proposal not supported for identity`](images/debug-transform-mismatch.png) |
| Access lists that don't mirror each other | Phase 2 | [`map_db_find_best did not find matching map`](images/debug-acl-mismatch.png) |

In the last two cases Phase 1 still succeeds, so `show crypto isakmp sa` looks healthy while no data gets through.

## One missing NAT rule bypasses the VPN

R1 also runs NAT so that headquarters can reach the internet. The router applies NAT before it checks what to encrypt, so branch traffic has to be exempted:

```
ip access-list extended NAT_ACL
 deny   ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
 permit ip 192.168.1.0 0.0.0.255 any
```

With that rule in place, [only internet traffic is translated](images/nat-working.png). We removed the `deny` line to test it. Branch traffic left R1 unencrypted, with 0 packets through the tunnel, while the tunnel itself still reported `ACTIVE`. Nothing on the router warns you.

![Zero packets encrypted while the tunnel looks healthy](images/nat-leak-router.png)

## Tunnel settings

| | |
| --- | --- |
| Key exchange | IKEv1, pre-shared key, Diffie-Hellman group 5 |
| Encryption | AES-256, ESP in tunnel mode |
| Integrity | HMAC-SHA-1 |

SHA-1 and group 5 are the strongest options in this IOS 12.4 image. On newer hardware, use IKEv2 with SHA-256 and group 14 or higher.

## Files

| Folder | Contents |
| --- | --- |
| [`configs/`](configs) | Final configuration of each router |
| [`captures/`](captures) | Wireshark captures from the link between R1 and R2 |
| [`gns3/`](gns3) | GNS3 project, ready to open |
| [`images/`](images) | Screenshots |

## Run it

1. Add a Cisco c3725 IOS 12.4 image to GNS3. Cisco images are licensed, so it isn't included here.
2. Unzip `gns3/ipsec-vpn-project.zip`, open `Project.gns3` and start all the devices.
3. From PC1, run `ping 192.168.3.10`. The first few pings time out while the tunnel is negotiated.
4. On R1, run `show crypto ipsec sa` and watch the packet counters go up.

The passwords and keys here are for this lab only.
