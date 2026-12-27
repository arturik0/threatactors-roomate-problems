# Threat Actors Have Roommate Problems Too

![Decster and SCKit fighting over one laptop](img/decster-vs-sckit.png)

Two remote-access crews, one Windows laptop, and the fight between them.

Both threat actors in this story, Decster and SCKit, were already researched and published by the community (see [Prior work](#prior-work) below). This is my own research on one infected laptop. I hope it adds some new details, mainly what the operators did after they got in, and I think it is a good example of two threat actors fighting each other over the same victim.

**Blog post:** [arturik0.github.io/threatactors-roomate-problems](https://arturik0.github.io/threatactors-roomate-problems/)

## What happened

A friend got a UAC prompt on his laptop that he did not trigger, and then found a new local user called `addmin`. I checked the machine and found two threat actors on it, not related to each other.

The first one, Decster, got in by phishing and stayed for 102 days with SimpleHelp and ScreenConnect. He used a fake Windows PIN prompt, a keylogger with a credential harvester and a fake "Working on updates" screen to hide what he was doing.

The second one is SCKit. Its operator got into Decster's own ScreenConnect server, pushed a rebranded ScreenConnect client to the laptop through it and uninstalled Decster's clients. Decster tried twice to remove him. Both tries needed a UAC prompt, and my friend answered No.

The whole story with the technical details is in the blog post.

![The Devil Panel page](img/devil_panel_page.png)

*The SCKit operator calls his panel "Devil Panel".*

## Repository

| Path | Content |
|---|---|
| [`index.md`](index.md) | The blog post (source of the GitHub Pages site) |
| [`iocs/`](iocs/) | IoCs for both actors: CSV, JSON and plain blocklists. See [`iocs/README.md`](iocs/README.md) |
| [`img/`](img/) | Infrastructure map and screenshots, including some that are not in the post |

```
iocs/
├── all.csv / all.json        every indicator, one per row
├── blocklists/               domains.txt, ips.txt, sha256.txt
├── case-a-decster/           network, files, host, telegram
└── case-b-devil-panel/       network, files, host, telegram (SCKit)
```

There are no malware samples and no complete attacker scripts in this repository. Telegram tokens are cut in the screenshots.

## Prior work

Research already published by the community on these actors.

SCKit:

- Huntress, [SCKit Worm Installs Rogue ScreenConnect Clients and Session Cookie Relays Across Hundreds of Endpoints](https://www.huntress.com/blog/sckit-worm-rogue-screenconnect), 11 Nov 2026
- Blackpoint Cyber, [ScreenConnect Attack: SCKit Turns Remote Support Into an Attack Platform](https://blackpointcyber.com/blog/screenconnect-attack-sckit/), 11 Nov 2026
- Microsoft Threat Intelligence, [SCKit abuses ScreenConnect to deploy remote access and target technician sessions](https://microsoft.com/en-us/security/blog/2026/11/13/sckit-abuses-screenconnect-deploy-remote-access-target-technician-sessions), 13 Nov 2026
- BleepingComputer, [New worm-like 'SCKit' malware targets MSPs in ScreenConnect attacks](https://www.bleepingcomputer.com/news/security/new-worm-like-sckit-malware-targets-msps-in-screenconnect-attacks/), 12 Nov 2026

Decster infrastructure:

- Group-IB, "Operation Fake Badge", 16 Dec 2026
- Cato Networks, report on SimpleHelp abuse, 3 Nov 2026
