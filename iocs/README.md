# 🧾 Indicators of compromise

67 indicators from one investigated Windows laptop, split by actor. Background: [the blog post](https://arturik0.github.io/threatactors-roomate-problems/).

Values here are in **plain form** (not defanged) so tools can read them. Do not browse to them.

## Layout

```
iocs/
├── all.csv                   every indicator, one per row
├── all.json                  the same rows as JSON
├── blocklists/
│   ├── domains.txt           10 domains
│   ├── ips.txt               6 IPv4 addresses
│   └── sha256.txt            3 file hashes
├── case-a-decster/
│   ├── network.csv           domains, IPs, URL                      (9)
│   ├── files.csv             hashes, file names, server key hash    (13)
│   ├── host.csv              paths, service, mutex, strings, IDs    (13)
│   └── telegram.csv          bot IDs and chat IDs                   (7)
└── case-b-devil-panel/
    ├── network.csv           domains, IPs                           (8)
    ├── files.csv             installer hash, MSI codes              (3)
    ├── host.csv              account, tasks, paths, strings, ID     (12)
    └── telegram.csv          bot ID and chat ID                     (2)
```

## Columns

| Column | Meaning |
|---|---|
| `case` | `A-Decster` or `B-DevilPanel` (the SCKit kit, which its operator brands "Devil Panel") |
| `type` | `domain`, `ipv4`, `url`, `sha256`, `sha1`, `md5`, `filename`, `path`, `service`, `mutex`, `account`, `scheduled-task`, `string`, `screenconnect-instance-id`, `simplehelp-shpkhash`, `msi-product-code`, `msi-upgrade-code`, `telegram-bot-id`, `telegram-chat-id` |
| `value` | The indicator |
| `note` | Role, port, or status |

## Notes before you use them

- **Status is as of 24 to 27 December 2026.** "gone" in a note means the name no longer resolved on those days.
- **IP addresses belong to hosting providers** and can be handed to a new customer at any time. Use them for hunting in historical logs first, and for blocking with an expiry date.
- **The Case A file hashes for `document.exe` are a genuine, vendor-signed SimpleHelp client** carrying the attacker's settings. The hash identifies this configured copy, not the product in general.
- **File names and strings** (for example `key2.vbs`, `LockedForm`, `c=Trape`) are for hunting in script block logs (event 4104), command lines and scheduled tasks. Some are generic, so combine them.
- **Telegram:** only bot IDs (the number before the colon in a token) and chat IDs are listed. Full tokens are not published. The bots were reported to Telegram on 27 December 2026.
- **ScreenConnect instance IDs** appear in service names and install folders, in the form `ScreenConnect Client (<id>)`.
