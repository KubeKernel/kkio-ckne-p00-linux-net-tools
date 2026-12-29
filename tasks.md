# CKNE Prerequisite 00 — Linux Network Tools

Hands-on tasks and reference commands for Prerequisite 00 of the CKNE course.

**Covers prerequisites for:** Lab 01 CNI, Lab 02 Services and DNS, Lab 04 Security, and Lab 05 Observability.

You need to be comfortable running these tools without thinking.
Every CKNE lab uses at least three of them. This lab drills each one
in isolation using only a Docker container — no Kubernetes needed.

---

## Setup

```bash
docker run --rm -it --cap-add NET_ADMIN --cap-add NET_RAW \
  --name netlab nicolaka/netshoot:latest bash
```

All tasks below run inside that container unless stated otherwise.

Start a controlled local HTTP endpoint for the Task 7 checks:

```bash
python3 -u -m http.server 8080 --bind 127.0.0.1 >/tmp/http-server.log 2>&1 &
sleep 1
ss -ltnp                       # python3 should be listening on 127.0.0.1:8080
cat /tmp/http-server.log       # first line confirms it started
```

---

## Task 1 – `ip link`: Interface Enumeration

```bash
ip link show
ip link show lo
ip -brief link show
ip link show eth0                  # the MTU is in this output, not in -brief
cat /sys/class/net/eth0/mtu        # the same number, exported by the kernel as a file
```

**Understand:**
- `state UP` vs `state DOWN` vs `UNKNOWN`
- `mtu` value and why it matters for tunnels (WireGuard, VXLAN add overhead)
- `link/ether` MAC address vs `link/loopback` with an all-zero address for loopback
- Interface naming: `eth0`, `veth*`, `cilium_wg0`, `cilium_net`

**Exercise:** What is the MTU of `eth0`? What happens if two ends of a tunnel have mismatched MTU?
Task 4 uses this number to test a packet that just fits and one that does not.

---

## Task 2 – `ip addr`: Address Inspection

```bash
ip addr show
ip addr show eth0
ip -4 addr show
ip -6 addr show
```

**Understand:**
- `inet` (IPv4) vs `inet6` (IPv6) prefixes
- `/24`, `/32` CIDR prefix lengths and their meaning
- `brd` is the broadcast address, the last address of the subnet
- `scope global` vs `scope host` vs `scope link`
- `dynamic` flag (DHCP-assigned)

**Exercise:** What is the broadcast address of `10.244.1.0/24`? Compute it with a command:

```bash
ipcalc -b -n -m 10.244.1.77/24     # NETMASK, BROADCAST (10.244.1.255) and NETWORK
```

`ipcalc` is a useful additional helper, not part of the `ip` command. It is
useful for checking subnet arithmetic, host ranges and whether an address
belongs to a CIDR block.

What does a `/32` host route mean? (It has no broadcast address: it names one host.)

---

## Task 3 – `ip route`: Routing Table

```bash
ip route show
ip route show table main
ip route get 8.8.8.8
ip route get 10.244.2.5
```

**Understand:**
- Default route: `default via <gw> dev eth0`
- Connected routes: `10.244.0.0/24 dev eth0 proto kernel scope link`
- `proto kernel` vs `proto static` vs `proto bird`
- `ip route get` — which route would a packet actually use? (longest prefix match)
- `src` hint in route entries

**Exercise:** Add and delete a static route:
```bash
ip route add 192.168.100.0/24 via 172.17.0.1
ip route show | grep 192.168
ip route get 192.168.100.7          # now matches the more specific /24 route
ip route del 192.168.100.0/24
ip route show                      # the table is back to the original routes
```

---

## Task 4 – `ping`: Connectivity and Latency

```bash
ping -c 4 8.8.8.8
ping -c 4 -W 1 198.51.100.1  # RFC 5737 documentation IP — will time out
ping -c 20 8.8.8.8 | tail -3  # statistics: min/avg/max/mdev
ping -s 1400 -c 4 8.8.8.8    # large packet — tests MTU
ping -M do -s 1472 -c 1 8.8.8.8   # Dont Fragment: 1472 + 8 + 20 = 1500 = MTU of eth0, fits
ping -M do -s 1473 -c 1 8.8.8.8   # one byte more: the kernel refuses, "message too long"
```

**Understand:**
- ICMP echo request (type 8) / echo reply (type 0)
- `time=` field: RTT in milliseconds
- Packet loss percentage
- `mdev` = jitter (standard deviation)
- `Destination Host Unreachable` vs `Request timeout` — what each means

---

## Task 5 – `tcpdump`: Packet Capture

```bash
# Basic capture on eth0
tcpdump -i eth0 -nn -c 10

# Capture ICMP only (ping from another terminal)
tcpdump -i eth0 icmp -nn -c 4

# Capture DNS on all interfaces (Docker's embedded resolver listens on 127.0.0.11)
tcpdump -p -i any port 53 -nn -c 10

# Capture TCP SYN packets
tcpdump -p -i any 'tcp[tcpflags] & tcp-syn != 0' -nn -c 10

# Write to file and read back
tcpdump -i eth0 -c 20 -w /tmp/capture.pcap
tcpdump -r /tmp/capture.pcap -nn
```

**Understand:**
- `-nn` suppresses name resolution (critical for speed)
- `-i any` captures all interfaces; the `any` pseudo-device cannot enable promiscuous mode, so `-p` avoids that request
- Docker's embedded DNS resolver listens on loopback at `127.0.0.11`, so ordinary DNS lookups may never cross `eth0`
- BPF filter syntax: `host`, `port`, `proto`, `net`
- Output format: `timestamp src > dst: flags [...]`
- TCP flags: `S` (SYN), `SA` (SYN-ACK), `A` (ACK), `F` (FIN), `R` (RST), `P` (PSH)

**Exercise:** Run `ping 8.8.8.8` in one terminal and capture only that ICMP traffic
from another terminal. Identify the request and reply packets.

---

## Task 6 – `nslookup` and `dig`: DNS Debugging

```bash
nslookup google.com
nslookup google.com 8.8.8.8     # use explicit resolver

dig google.com
dig google.com +short
dig google.com A
dig google.com AAAA
dig -x 8.8.8.8                   # reverse lookup
dig @8.8.8.8 google.com          # query specific server
dig @8.8.8.8 google.com +trace +time=3 +tries=1 | head -20   # follow delegation from root
```

**Understand:**
- `A` record (IPv4), `AAAA` (IPv6), `CNAME` (alias), `SRV` (service)
- `ANSWER SECTION` vs `AUTHORITY SECTION`
- TTL (time to live) values
- `NOERROR` means the server answered successfully; `NXDOMAIN` means the name does not exist; `SERVFAIL` means the DNS server failed while processing the query
- `+short` prints only answers; `+trace` follows delegation from the root servers down to the authoritative server (output can be long)
- Why Kubernetes uses `ndots:5` (search domain resolution order)

---

## Task 7 – `curl`: HTTP Debugging

Check the controlled local endpoint from Setup and compare status codes:

```bash
ss -ltnp
curl -sv http://127.0.0.1:8080/ -o /dev/null
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/          # 200
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/nothing    # 404
curl -s -o /dev/null -w "%{http_code}\n" -H "Host: myapp.local" http://127.0.0.1:8080/
curl -s -o /dev/null -w "%{http_code}\n" --resolve myapp.local:8080:127.0.0.1 http://myapp.local:8080/
```

Generic reference commands against other hosts:

```bash
curl -v http://example.com
curl -s -o /dev/null -w "%{http_code}\n" http://example.com
curl -H "Host: myapp.local" http://10.0.0.1/
curl -k https://self-signed.example.com          # skip TLS verify
curl --resolve myapp.local:80:10.0.0.1 http://myapp.local/
```

Timing breakdown against the local endpoint and an HTTPS endpoint when reachable:

```bash
curl -s -o /dev/null -w "
  dns_lookup:   %{time_namelookup}s
  tcp_connect:  %{time_connect}s
  tls_handshake:%{time_appconnect}s
  ttfb:         %{time_starttransfer}s
  total:        %{time_total}s
" http://127.0.0.1:8080/

curl -s -m 10 -o /dev/null -w "
  dns_lookup:   %{time_namelookup}s
  tcp_connect:  %{time_connect}s
  tls_handshake:%{time_appconnect}s
  ttfb:         %{time_starttransfer}s
  total:        %{time_total}s
" https://ifconfig.me
```

`tail` reads the server log, the other side of the conversation: every request
we sent, with its path and status code.

```bash
tail -n 12 /tmp/http-server.log
```

**Understand:**
- `-v` verbose: shows request/response headers, TLS negotiation
- `-s` silent: hides the progress meter
- `-H` injects custom headers (used with Gateway API `Host:` matching)
- `-k` / `--insecure` skips cert verification (lab use only)
- `-w` write-out format for timing fields
- `ss -ltnp` shows listening TCP sockets and the owning process
- HTTP status codes: `200 OK`, `301/302 redirect`, `404`, `503 Service Unavailable`

---

## Task 8 – `/proc` and `sysctl`: Kernel Introspection

```bash
# Resource limits (inside the container)
cat /proc/$$/limits | grep -E "Max locked|Max open"

# Network kernel parameters (shown from inside the container)
sysctl net.ipv4.ip_forward
sysctl net.ipv4.conf.all.rp_filter
if [ -e /proc/sys/net/bridge/bridge-nf-call-iptables ]; then
  sysctl net.bridge.bridge-nf-call-iptables
else
  echo "br_netfilter is not loaded: bridge-nf-call-iptables is unavailable"
fi

# Kernel keys (run on the host, not inside the container)
sysctl kernel.keys.maxkeys
sysctl kernel.keys.root_maxkeys
```

**Understand:**
- `ip_forward=1` is required on every Kubernetes node to route pod traffic
- `rp_filter=1` is strict reverse-path filtering; `2` is loose. It checks that a packet's source address is reachable back through a valid route
- `bridge-nf-call-iptables=1` routes bridge traffic through iptables (kube-proxy needs this). The key exists only when the host `br_netfilter` module is loaded; a missing key is evidence the module is absent or unloaded
- `RLIMIT_MEMLOCK` — Cilium needs `unlimited` to load BPF maps into the kernel
- `kernel.keys.maxkeys` / `root_maxkeys` limit how many kernel keys users and root can hold; keyrings store keys and credentials for kernel subsystems and containers such as kind and Cilium. These values are queried on the host, so always record where each observation was made

---

## Cleanup

From the host, stop the container. With `--rm`, stopping removes it; exiting the
interactive shell also removes it.

```bash
docker stop netlab
docker ps --filter name=netlab   # expected: header only, no container row
```

---

## Summary: Tool → CKNE Lab Mapping

`ipcalc` (Task 2) is a helper for subnet arithmetic; `ss` (Setup/Task 7) shows listening sockets and the owning process.

| Tool | Used in Labs |
|------|-------------|
| `ip link / addr` | lab01, lab04 (cilium_wg interface) |
| `ip route` | lab01, lab03 (egress routing) |
| `ping` | lab01, lab02 (connectivity), lab05 (latency) |
| `tcpdump` | lab01 (packet inspection), lab04 (verify encryption) |
| `nslookup / dig` | lab01, lab02 (CoreDNS), lab03 |
| `curl` | lab02, lab03, lab04, lab05 (timing) |
| `sysctl` | lab01 (kernel prereqs), setup |

**Related prerequisite:** Prerequisite 00b – Network Namespaces.

**Next:** Prerequisite 01 – IP Addressing and Routing.

## Related CKNE labs

This module supports Lab 00, Lab 01, Lab 02, Lab 04, and Lab 05. Its kernel checks are especially important before Prerequisite 11 – Cilium.

<!-- advanced:start -->
## Optional advanced videos (for the very curious only)

- Advanced 00: socket(): address families, socket types and the file descriptor (AF_INET, AF_PACKET, AF_NETLINK)
- Advanced 01: netlink: sendmsg() and recvmsg() between ip and the kernel (RTM_NEWLINK, RTM_GETROUTE)
- Advanced 02: connect() and the TCP three-way handshake, SYN retransmit with doubling delay
- Advanced 03: /proc and sysctl: reading and writing kernel state
- Advanced 06: setsockopt(SO_ATTACH_FILTER): packet socket and classic BPF in tcpdump
- Advanced 11: net_device, ifindex and the device name hash
- Advanced 13: Socket hash tables (inet_hashtables)
- Advanced 21: Classic BPF virtual machine: how a tcpdump filter runs
<!-- advanced:end -->
