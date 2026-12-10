# Linux router with static routing

Lab project from my ASIX course (Network Systems Administration) at La Salle Gràcia, Barcelona.

**Goal:** connect three Ubuntu Server machines in two separate networks, turn the middle one into a router, and give the whole network a way out to the Internet.

## The network

Starting block: `10.14.208.0/21`, split into two point-to-point links. Each link needs 2 hosts + network address + broadcast = 4 addresses, so a **/30** (255.255.255.252).

```
        red1 10.14.208.0/30          red2 10.14.208.4/30
 PC1 ------------------------ PC2 ------------------------ PC3 ---- NAT ---- Internet
 .2                        .1    .6                      .5      10.0.2.15
                          (router)                    (Internet exit)
```

| Machine | Interface | Network | IP | Route |
|---|---|---|---|---|
| PC1 | `enp0s3` | red1 | `10.14.208.2/30` | default via `10.14.208.1` (PC2) |
| PC2 | `enp0s3` | red1 | `10.14.208.1/30` | - |
| PC2 | `enp0s8` | red2 | `10.14.208.6/30` | default via `10.14.208.5` (PC3) |
| PC3 | `enp0s3` | VirtualBox NAT | DHCP (`10.0.2.15`) | default to the Internet |
| PC3 | `enp0s8` | red2 | `10.14.208.5/30` | `10.14.208.0/30` via `10.14.208.6` (PC2) |

## How it works

1. **Static IPs with netplan:** each machine has a fixed address and its routes in `/etc/netplan/00-installer-config.yaml` ([configs](configs/)).
2. **PC2 is the router:** it has a card in each network and **`net.ipv4.ip_forward=1`**, so it passes packets from one network to the other. It's set permanently in `/etc/sysctl.d/99-forward.conf`. PC1 and PC3 keep it at 0.
3. **Routes in both directions:** PC1 sends everything to PC2, and PC2 sends everything to PC3. PC3 already has its default route to the Internet, so it gets a **static route** back to `red1` through PC2. Without it, replies would never reach PC1.
4. **Built from clones:** PC2 and PC3 are full clones of PC1 with **new MAC addresses**, then renamed (`/etc/hostname`, `/etc/hosts`). The forwarding file copied over from PC2 was removed on PC3, because PC3 is not a router.

## Testing

- **ping from PC3:** PC2 answers with `ttl=64` and PC1 with `ttl=63`. The TTL drops by one at each router, which proves the packet went through PC2. `8.8.8.8` answers through NAT.
- **traceroute in both directions:** PC3 → PC1 and PC1 → PC3 each take two hops, with PC2 first and then the destination.

## Things I had to watch out for

- **Clone the MAC, break the config:** the original netplan file matched the card by `macaddress`. Clones get a new MAC, so that block has to go or the card is left with no IP.
- **Install tools before cutting the Internet:** `traceroute` was installed on PC1 while it still had NAT, so the clones already had it.
- **`/proc` lives in RAM:** `ip_forward` is read from `/etc/sysctl.d/` at boot, so the change needs a reboot or `sysctl --system`.
- **YAML indentation:** spaces only, never tabs, or `netplan apply` fails.

Report with screenshots and my handwritten plan: [`routing-lab-report.pdf`](routing-lab-report.pdf) (in Spanish)

## Skills

Linux · Ubuntu Server · netplan · Static routing · IP forwarding · Subnetting (/30) · NAT · VirtualBox · ping and traceroute
