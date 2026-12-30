# asnblock: block countries, hosting providers, VPNs and Tor on Linux by ASN

[Česky](README.cs.md)

Blocks whole networks on a Linux server instead of single addresses: by the country
where the network (ASN) is registered, by ASN, and by public VPN and Tor lists.
This also catches providers whose servers are in a different country from the one
they are registered in.

One Python file with no pip packages, IPv4 and IPv6, refreshed daily by a systemd timer.
The default configuration produced about 138,000 IPv4 and 96,000 IPv6 ranges on
2026-12-30.

- **Firewall:** `ipset` + `iptables`, new inbound connections on every port
- **nginx:** an `$asn_blocked` variable based on the real client IP, also behind Cloudflare

## When it helps

- **Geoblocking a server** without a GeoIP account or licence key
- **Blocking cloud and hosting networks** that bots and scanners often run from
- **Blocking VPN and Tor exit addresses** in the firewall and in nginx
- **Sites behind Cloudflare**, where the firewall sees only Cloudflare's addresses

## Before you run it

- **You can lock yourself out of SSH.** Put your own address in `protect` first and
  have your provider's console at hand.
- **The defaults are strict.** They block the 59 countries rated "Not Free" by Freedom
  House in 2026 (including Turkey, the UAE, Thailand and Vietnam), plus Hong Kong, Macao
  and the US. `US` also blocks Googlebot, GitHub webhooks, link
  previews and some company networks. Remove what you don't want from `countries`.
- What counts is the ASN's registration country, not who owns the addresses. Ranges
  announced through a network from another country pass until you add it to `asns`.
- It does not replace updates, strong passwords and 2FA. Attackers can come from elsewhere.

## Install

Requires Python 3.8+, `curl`, `ipset`, `iptables` and optionally nginx.

```sh
git clone https://github.com/sutashipodezz/blokni-bubaka.git && cd blokni-bubaka
sudo install -m 750 asnblock.py /usr/local/sbin/
sudo mkdir -p /etc/asnblock && sudo cp config/* /etc/asnblock/
sudoedit /etc/asnblock/protect                 # your address, required
sudo /usr/local/sbin/asnblock.py --dry-run     # counts only, changes nothing
sudo /usr/local/sbin/asnblock.py
sudo cp systemd/* /etc/systemd/system/ && sudo systemctl daemon-reload
sudo systemctl enable --now asnblock.timer asnblock-boot.service
```

For nginx, put the contents of `nginx/asnblock-snippet.conf` in a `server` block. Behind
Cloudflare, nginx must know the real IP (`set_real_ip_from` and
`real_ip_header CF-Connecting-IP`).

## Configuration (`/etc/asnblock`)

| File | Meaning |
|---|---|
| `countries` | ASN registration countries to block |
| `asns` | further individual networks |
| `lists` | URLs of address lists to block |
| `protect` | your own addresses, never blocked |
| `allow-lists` | URLs of address lists that are never blocked |

If a download fails, the script stops and the previous state stays in force.

## Turn it off

```sh
sudo systemctl disable --now asnblock.timer asnblock-boot.service
sudo /usr/local/sbin/asnblock.py --remove
```

## Data sources

iptoasn.com, X4BNet/lists_vpn, the Tor Project, Cloudflare and Apple; country selection after Freedom House. Data is
downloaded directly from them under their own terms. The `asns` file is a personal
selection, not a claim that any company did anything wrong.

License: MIT
