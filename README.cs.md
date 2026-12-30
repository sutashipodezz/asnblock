# asnblock: blokování zemí, hostingů, VPN a Toru na Linuxu podle ASN

[English](README.md)

Blokuje na linuxovém serveru celé sítě, ne jednotlivé adresy: podle země, kde je
síť (ASN) registrovaná, podle čísla ASN a podle veřejných seznamů VPN a Toru.
Zachytí tak i poskytovatele, který má servery v jiné zemi, než kde je registrovaný.

Jeden soubor v Pythonu bez balíčků z pipu, IPv4 i IPv6, denní aktualizace přes systemd timer.
Výchozí nastavení dalo 30. 12. 2026 zhruba 138 000 rozsahů IPv4 a 96 000 rozsahů IPv6.

- **Firewall:** `ipset` + `iptables`, nová příchozí spojení na všech portech
- **nginx:** proměnná `$asn_blocked` podle skutečné IP, funguje i za Cloudflare

## K čemu se hodí

- **Geoblokace serveru** bez účtu a licenčního klíče ke GeoIP databázi
- **Blokování cloudů a hostingů**, odkud často chodí boti a skenery
- **Blokování adres VPN a Toru** ve firewallu i v nginx
- **Weby za Cloudflare**, kde firewall vidí jen adresy Cloudflare

## Než to spustíš

- **Můžeš si odříznout SSH.** Nejdřív zapiš svou adresu do `protect` a měj po ruce
  konzoli od poskytovatele serveru.
- **Výchozí nastavení je přísné.** Blokuje 59 zemí, které Freedom House v roce 2026 hodnotí
  jako „Not Free“ (včetně Turecka, Emirátů, Thajska a Vietnamu), k tomu Hongkong, Macao
  a USA. `US` zablokuje i Googlebota, webhooky z GitHubu,
  náhledy odkazů a část firemních sítí. Co nechceš, smaž z `countries`.
- Rozhoduje země registrace ASN, ne vlastník adres. Rozsahy oznamované přes síť z jiné
  země projdou, dokud ji nepřidáš do `asns`.
- Není to náhrada za aktualizace, silná hesla a 2FA. Útočník může přijít odjinud.

## Instalace

Potřebuješ Python 3.8+, `curl`, `ipset`, `iptables` a případně nginx.

```sh
git clone https://github.com/sutashipodezz/blokni-bubaka.git && cd blokni-bubaka
sudo install -m 750 asnblock.py /usr/local/sbin/
sudo mkdir -p /etc/asnblock && sudo cp config/* /etc/asnblock/
sudoedit /etc/asnblock/protect                 # tvoje adresa, povinné
sudo /usr/local/sbin/asnblock.py --dry-run     # jen spočítá, nic nezmění
sudo /usr/local/sbin/asnblock.py
sudo cp systemd/* /etc/systemd/system/ && sudo systemctl daemon-reload
sudo systemctl enable --now asnblock.timer asnblock-boot.service
```

Pro nginx vlož obsah `nginx/asnblock-snippet.conf` do bloku `server`. Za Cloudflare
musí nginx znát skutečnou IP (`set_real_ip_from` a `real_ip_header CF-Connecting-IP`).

## Nastavení (`/etc/asnblock`)

| Soubor | Význam |
|---|---|
| `countries` | země registrace ASN, které se blokují |
| `asns` | další jednotlivé sítě |
| `lists` | adresy seznamů k blokování |
| `protect` | tvoje adresy, nikdy se neblokují |
| `allow-lists` | adresy seznamů, které se nikdy neblokují |

Když stahování selže, skript skončí a platí předchozí stav.

## Vypnutí

```sh
sudo systemctl disable --now asnblock.timer asnblock-boot.service
sudo /usr/local/sbin/asnblock.py --remove
```

## Zdroje dat

iptoasn.com, X4BNet/lists_vpn, Tor Project, Cloudflare a Apple; výběr zemí podle Freedom House. Data se stahují
přímo od nich a platí pro ně jejich vlastní podmínky. Seznam `asns` je osobní
výběr, ne tvrzení, že některá firma něco provedla.

Licence: MIT
