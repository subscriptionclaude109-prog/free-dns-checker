# Free DNS Checker – DNS Propagation & Record Lookup

**Live tool:** [manamil.dev/tools/dns-checker-tool](https://manamil.dev/tools/dns-checker-tool)

A free, no-sign-up DNS checker that queries **29 public DNS resolvers worldwide** and compares every answer with the domain's own **authoritative nameservers**, so you can see at a glance whether a DNS change has propagated — or whether it was never saved in the first place.

## Features

- **Global propagation check** – 29 resolvers across Asia, Europe, the Americas, the Middle East, Africa, Oceania and Pakistan (Google, Cloudflare, Quad9, OpenDNS and more).
- **Authoritative comparison** – a propagation percentage based on how many resolvers match the domain's own nameservers.
- **39 record types** – A, AAAA, CNAME, MX, TXT, NS, SOA, CAA, PTR, SRV, DS, DNSKEY, HTTPS, SVCB and more, or *All records* at once.
- **"Why is my record not found?"** – explanations for empty answers, CNAME aliases and NXDOMAIN.
- **Email checks** – SPF, DKIM and DMARC TXT records.
- **DNSSEC details** – DS and DNSKEY records.
- **Custom DNS servers** – add any public resolver (stored only in your browser).
- **Region filter & auto re-check** – watch a change spread in real time.
- **Share & export** – a shareable link for every check and CSV export of all answers.
- **`dig` command** for each query, so you can repeat it in your terminal.
- Available in **English, Spanish, Chinese, Russian and Hindi**.

## Quick start

1. Open [the DNS checker](https://manamil.dev/tools/dns-checker-tool).
2. Enter a domain (e.g. `example.com`) and choose a record type, or **All records**.
3. Press **Check DNS** and read the propagation bar and per-resolver results.

Shareable URL format:

```
https://manamil.dev/tools/dns-checker-tool/domain/example.com/type/MX
```

## Troubleshooting cheat sheet

| Problem | Likely cause | What to check |
|---|---|---|
| Record not found everywhere | Added at the wrong DNS provider | `NS` record – which provider is in charge? |
| `www.example.com.example.com` | Panel appends the domain automatically | Enter only `www` as the host name |
| Some resolvers show the old IP | Old value still cached (TTL) | TTL column – wait until it expires |
| Authoritative answer is still old | Change was never saved | Your DNS provider's panel |
| Different IPs per region | CDN / GeoDNS by design | Not a problem if every answer is valid |
| New record missing on one resolver | Negative caching | Wait for the SOA minimum TTL |

### Email records

| Record | Name to check | Type |
|---|---|---|
| SPF | `example.com` | TXT |
| DMARC | `_dmarc.example.com` | TXT |
| DKIM | `selector._domainkey.example.com` | TXT |

### Flush your local DNS cache

```bash
# Windows
ipconfig /flushdns

# macOS
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder

# Chrome
chrome://net-internals/#dns  → "Clear host cache"
```

## More free tools

- [WHOIS Lookup](https://manamil.dev/tools/whois-lookup)
- [SSL Server Test](https://manamil.dev/tools/ssl-server-test)
- [All tools on manamil.dev](https://manamil.dev/tools)

## Author

Built by **Muhammad Manamil** – [manamil.dev](https://manamil.dev)

Found a bug or want a resolver added? [Open an issue](../../issues).
