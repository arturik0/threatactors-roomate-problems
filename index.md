---
layout: default
title: Hackers Have Roommate Problems Too
description: Two remote-access crews, one Windows laptop, and the fight between them.
---

*December 2026*

![Decster and SCKit fighting over one laptop](img/decster-vs-sckit.png)

Investigating a compromised machine, reversing what the attackers left on it and trying to understand what they did and why is, for me, one of the most satisfying things to do in security. This case gave me more of it than I expected.

## 0x00 The call

A friend called me and said he thinks something suspicious is going on with his laptop. The screen went black and a prompt asked him for administrator rights, and he had not started anything. He answered No. A few minutes later the same thing happened and he answered No again. Then he noticed a user on the machine that he never created. It was called `addmin`.

He disconnected the laptop and asked me to come and check. When I got there the PC was already offline, so all the work below is based on what the machine had recorded by then: event logs, registry, files left on the disk.

Keep that black screen and the two No answers in mind. I get back to them in 0x0B, and the explanation is funnier than I expected.

The short version: I found two threat actors on one laptop, with no relation to each other. The first one had been living there for 102 days. The second one is the kit known as SCKit. Its operator got into the first one's server, used it to push his own agent to the laptop and uninstalled the first one's agents. Then the first one tried to throw him out. I have the timestamps for all of it.

Both actors are already covered by published research (links in 0x11), mostly the delivery stage and the infrastructure. I am not going to repeat that work. What I hope to add is context from inside a victim machine: the scripts the operators ran after they got in, and evidence of one threat actor taking another one's place on the same host. That last part I did not find described anywhere.

[![Infrastructure map of both actors](img/infrastructure_map.svg)](img/infrastructure_map.svg)

*Click the map to open it in full size.*

## 0x01 TL;DR

1. Actor A, "Decster" (the name he logged in with). Initial access by phishing, then 102 days of persistence with SimpleHelp and ScreenConnect, which are legitimate remote-support products.
2. Actor B, SCKit. This is the kit already published under that name, and on his own server the operator calls it "Devil Panel". No phishing at all. He compromised Decster's ScreenConnect server and pushed his kit through it.
3. SCKit uninstalled Decster. Decster tried twice to uninstall SCKit, and Windows asked my friend for permission both times.
4. No CVE was exploited on the laptop and there is no custom implant. Signed vendor software, PowerShell, scheduled tasks and Telegram bots for exfiltration.
5. Both infrastructures still answered at the end of December 2026.

## 0x02 Initial access

On 6 September my friend clicked a link in an email and downloaded `document.zip` from `kabsoeualgovkil[.]com`. If you read the domain fast you see "gov" and "il" in it. If you read it slowly there is nothing there.

The zip was password protected, so mail and download scanners could not look inside. The password was `181818`. My wordlist needed less than a second for it, so I would not call it a strong one.

Inside there was a single file, `document.exe`. Windows recorded that it was started four times. I think this is simply what a silent installer looks like to a user: you double-click, nothing shows up, you try again. It already worked on the first click.

## 0x03 C2 config inside the signature

This is the part I liked the most.

`document.exe` is the genuine SimpleHelp remote access client. It is signed by the vendor and the signature verifies. So I was looking for the place where the attacker patched in his server address, and I could not find a patched byte. The address is stored inside the signature block of the file.

![The attacker's URL sits inside the signature block](img/A06_inside_signature.png)

How can a file carry attacker data and still have a valid signature? Authenticode signs a hash of the file. The signature itself is appended to the end of the same file, so this area cannot be part of the hash (a hash cannot include itself). And inside the signature structure there is a field called "unauthenticated attributes". It is meant for things that are added after signing, like a counter-signature, and as the name says, nothing protects it. You can write there whatever you want and Windows will still show the file as validly signed.

SimpleHelp uses this field by design. The vendor signs one binary, and every customer's server writes its own settings into that field when it hands out the installer. The attacker did not have to break anything. He installed a SimpleHelp server and it did the stamping for him.

This is what his server wrote into the file:

![Settings recovered from the signature block](img/A05_settings.png)

Silent install, no UI, no confirmation, no shortcuts, and the C2 at `144.91.98[.]162:8181`. So when you see "signed by the vendor" on a remote access tool, you still know nothing about where it connects to.

## 0x04 Why RMM tools

Both actors here used remote monitoring and management (RMM) software as their backdoor. In MITRE ATT&CK this is T1219, and it is easy to see why it is popular.

The binaries are signed and well known, so most security products call them "remote admin tool" at worst. The Decster server that controlled this laptop for three months was flagged by 1 engine out of 93 when I looked it up. You also get all the features for free: screen control, file transfer, command execution, unattended access, a SYSTEM service that survives a reboot. And the traffic looks like an IT support session, because technically that is what it is.

About ninety seconds after SimpleHelp was installed it pulled a ScreenConnect client to the machine as a second channel. Two more ScreenConnect clients were added during September, each one pointing to a different relay. So Decster had four ways into this laptop.

## 0x05 Recovering the scripts

I was able to recover the scripts that the operator ran on the laptop, even though he deleted the files after running them. Everything in 0x06 to 0x08 comes from these scripts.

The reason it was possible: his tools were small `.bat` and `.vbs` wrappers around a PowerShell payload, and PowerShell writes the code it is going to run into the Windows event log. This is script block logging, event 4104, and for code that looks suspicious PowerShell does it by itself. The log holds the code as PowerShell received it, so I got the payload and not the wrapper.

What I did:

1. Exported the `Microsoft-Windows-PowerShell/Operational` log from the laptop.
2. Filtered event 4104. A long script is split over many events, and each one has a script block ID and a "part X of Y" counter.
3. Grouped the parts by ID, sorted by part number and joined them back.

The keylogger came out as 2,478 lines this way. The attacker deleted his files, but Windows kept a copy.

## 0x06 Fake PIN prompt

Two days after the infection the operator pushed a script that draws a fake "Windows Security" window with the text "Making sure it's you" and a field for the login PIN. You cannot move, minimise or close it. A timer puts it back on top every half second, and the Cancel button does nothing. What you type goes to Telegram together with the user name and the computer name:

![The PIN goes to a Telegram bot](img/S04_pin_send.png)

The attackers were nice enough to leave their Telegram bot tokens hardcoded in every script, so I did not have to guess where the data goes. (I cut the tokens in the screenshots and reported the bots to Telegram.)

Why would he need the PIN if he already controls the machine? A remote operator gets the same lock screen as everybody else. With the PIN he can unlock the laptop at night, when nobody sits in front of it.

## 0x07 Keylogger

In week twelve he pushed the keylogger. It is a PowerShell script of about 94,000 characters that deletes its own file, compiles a C# class in memory and sets a low-level keyboard hook. Every keystroke is saved with the title of the window it was typed into, and the clipboard is saved too.

There is also a harvesting part. At start and at every midnight it reads what Windows already has stored: Credential Manager, saved RDP and PuTTY sessions, the auto-logon password and all the Wi-Fi passwords. Once a day a readable report is sent to Telegram.

Two days later he pushed the same script again with one change. The reports now go to a group chat and not to a private one, so I assume more people wanted to read them.

![Bot and chat configuration of the second keylogger](img/S08_keylog_new_chat.png)

A few days after that, another script opened the web version of the phone's SMS app in the browser, three times. Passwords from the keylogger and one-time codes from SMS are what you need for account takeover. The phone was never paired with the browser, so all he got was the welcome page.

## 0x08 The curtain

On 7 December he pushed a script with this header:

![Header of the curtain script](img/S09_curtain_header.png)

V7.0, so I guess the first six versions were less stealthy.

The script covers all the monitors with the blue Windows screen: "Working on updates, 0% complete. Don't turn off your PC." I call it the curtain. Three things in the code make it useful for the operator:

1. The window is excluded from screen capture. The remote-control tool does not see it, so the victim sees a blue screen and the operator sees the normal desktop.
2. The window is click-through. His remote clicks go to the desktop under it.
3. The mouse cursor is replaced with an empty one, so the user does not see it moving.

So the user waits for an "update" to finish while somebody works on the desktop behind it. What exactly he did there I cannot see. I can only say that this day has the most traffic of the whole 102 days.

## 0x09 Takeover

On 17 December at 09:16:15 my friend opened the laptop. Eighteen seconds later Decster's main ScreenConnect client reconnected to its server and right away executed a command that was queued for it, 10,541 characters long. Ten seconds later the local administrator `addmin` existed. Half a minute after that an installer and a watchdog were registered as scheduled tasks.

At first I assumed this was Decster again. It was not. A ScreenConnect client accepts commands only from the server whose key it was built with, so the command did come from Decster's server. But the thing it installed reports to a different operator, with a different Telegram bot and chat:

![The launcher of the second kit](img/T01_launcher.png)

So somebody got into Decster's ScreenConnect server and used it to push his own backdoor to Decster's victim. How he got into that server I do not know. The kit itself is known. It was published in November 2026 as SCKit, and what I found matches the published indicators: the same relay domain, the same `UpdateConnect` renaming, the same "Windows Update Agent" label, port 88 and the `addmin` user. The published research describes it spreading through ScreenConnect servers of IT service providers. In my case the "service provider" was another criminal.

## 0x0A The kit

The installer of the kit is a batch file of 566 lines, and it is easy to read because the author commented everything. The comments look like notes from debugging on other people's machines:

![The author's notes](img/T04_installer_notes_2.png)

After it verifies that its own client is running, it gets to step 7:

![Step 7: removing the other ScreenConnect installations](img/T05_installer_remove.png)

"Removing the other ScreenConnect installations". On this laptop it took eight seconds to remove all three of Decster's ScreenConnect clients. There is also a watchdog task that runs every five minutes and reinstalls the client if somebody removes it. The new roommate changed the locks.

The package calls itself "Devil Panel Agent 01". Inside is a regular ScreenConnect client where every file was renamed to `UpdateConnect.*`, and this is how it describes itself to Windows:

![The disguise](img/B05_disguise_label.png)

"Windows Update Agent", and the icon is a blue shield with a white check mark. In the config every sign of a connection is turned off: no banner, no tray icon, no notification, and consent is given automatically. All of these are normal product settings, he did not need to patch anything.

And this is what his server shows to a visitor:

![The Devil Panel page](img/devil_panel_page.png)

It is the standard ScreenConnect guest page with a custom theme: new name, new logo, red on black. I did not see the "Devil Panel" branding in any of the published SCKit reports, so I am adding it here. I have to admit the logo is not bad.

One limitation I should mention. I have much less on SCKit than on Decster, and the reason is simple: his agent connected at 10:47 and by 13:37 the laptop was offline. He had less than three hours on the machine, against 102 days for Decster. So I can show his kit and his panel, but I did not see him run any post-exploitation tooling like I did for Decster.

## 0x0B The fight

Now back to the black screen.

| Time | Who | What |
|---|---|---|
| 09:16:33 | SCKit | The queued command runs through Decster's client. `addmin` is created and two tasks are registered. They cannot start because the laptop is on battery. |
| 09:53:24 | Decster | Notices after 37 minutes and pushes `Remove-DevilPanelAgent.cmd`. It needs admin rights, so Windows shows a UAC prompt to the user. |
| 09:53:38 | My friend | No. |
| 10:03:56 | Decster | Second try, `Stop-ScSpreader.cmd`. Another UAC prompt. |
| 10:05:27 | My friend | No. |
| 10:46:41 | | The laptop is connected to power. |
| 10:47:19 | SCKit | The install task fires. The new agent is installed and connected. |
| 10:47:46 | SCKit | Decster's ScreenConnect clients are uninstalled. |
| 13:37 | My friend | Sees `addmin`, disconnects the laptop and calls me. |

The black screen was UAC, the dimmed "Do you want to allow this app to make changes?" prompt. And the one asking for administrator rights was the first attacker, who was trying to remove the second attacker.

Decster lost because of a small technical detail. Files that he pushed through his ScreenConnect session ran with the rights of the logged-in user. To remove a SYSTEM service he had to elevate, and elevation means a prompt in front of a person who did not expect it. My friend did the correct thing, you answer No to an elevation prompt that you did not trigger. It just happened that on this morning the only one who tried to clean malware from the laptop was the other malware operator, and he was refused twice.

I also like the name of the second script, `Stop-ScSpreader`. You do not give a script such a name the first time you see a problem. My guess is that Decster already saw this kit landing on his other victims.

And yes, the laptop went offline at 13:37. I did not make it up.

## 0x0C Still alive?

Between 24 and 27 December I checked both infrastructures in a passive way: public DNS, scan archives and a third-party scanning service. I did not connect to any of their systems myself.

| | Up | Gone |
|---|---|---|
| Decster | Both SimpleHelp servers, both relay names | The phishing domain and the first ScreenConnect domain |
| SCKit | The panel, the spreader | One host name of the panel. Another one shows a malware warning from the CDN. |

For Decster the delivery side is gone but the C2 side is up, so machines that were infected before are still reachable for him. SCKit was fully working, weeks after the first public reports on the campaign.

## 0x0D LLM-written code?

I suspect it for both kits, but I cannot prove it.

The keylogger report starts with an explanation that nobody writes for himself: "This file is not keystroke data. It is a host-store read produced once at script start... Nothing here was typed by the user." The curtain script has a header that sounds like a product page, "Professional Stealth Update Script (V7.0 - BLUE - STEALTH)". The fake PIN script has comments in Arabic that say more or less "position changed to the middle", which is what an assistant writes after you ask it to move a button. And the SCKit installer documents its failure cases better than most of the production code I get to review.

A careful human developer could produce the same, so I leave it as a suspicion.

## 0x0E Unknowns

- What the phishing email said. It does not exist anymore.
- Where the victim got the zip password from.
- How the SCKit operator got into Decster's server.
- If SCKit is one operator or several people who share the kit.
- The content of the 10,541 character command. The log has only the length.
- What the SCKit operator planned to do on the machine. He did not get the time (see 0x0A).
- If something was actually stolen. I saw the tools and not the result.
- Who they are. I am not doing attribution here.

## 0x0F Lessons

1. If you get an elevation prompt that you did not trigger, answer No. It worked here, even if this time it saved the wrong guy for an hour.
2. Look for remote-support tools that nobody in the house or the company installed: services, scheduled tasks, folders under ProgramData. The exact names from this case are in the IoC files.
3. A valid signature on a remote access tool says nothing about the server it connects to. Check the destination.
4. Enable PowerShell script block logging and give the log enough space. Without it I would have had file names and nothing else.
5. A password-protected archive that arrives by email is suspicious by itself. The password is there against your scanner.
6. Finding one intruder does not mean there is only one. If I had stopped after Decster I would have missed half of the story.

## 0x10 IoCs

Addresses in this post are written with `[.]`. The full list for both actors (domains, IPs, hashes, host artifacts, Telegram bot and chat IDs) is in the repository as CSV, JSON and plain blocklists:

[github.com/arturik0/threatactors-roomate-problems/tree/main/iocs](https://github.com/arturik0/threatactors-roomate-problems/tree/main/iocs)

A few notes on how this was done. The analysis was static only, in an offline VM, and nothing was executed. I did not log in to any attacker system and I did not use their tokens. The four Telegram bots were reported to Telegram on 27 December 2026. There are no victim details in this post or in the repository.

## 0x11 Prior work

These reports cover the same actors, and I recommend reading them for the delivery stage and the wider campaigns.

On SCKit:

- Huntress, [SCKit Worm Installs Rogue ScreenConnect Clients and Session Cookie Relays Across Hundreds of Endpoints](https://www.huntress.com/blog/sckit-worm-rogue-screenconnect), 11 Nov 2026
- Blackpoint Cyber, [ScreenConnect Attack: SCKit Turns Remote Support Into an Attack Platform](https://blackpointcyber.com/blog/screenconnect-attack-sckit/), 11 Nov 2026
- Microsoft Threat Intelligence, [SCKit abuses ScreenConnect to deploy remote access and target technician sessions](https://microsoft.com/en-us/security/blog/2026/11/13/sckit-abuses-screenconnect-deploy-remote-access-target-technician-sessions), 13 Nov 2026
- BleepingComputer, [New worm-like 'SCKit' malware targets MSPs in ScreenConnect attacks](https://www.bleepingcomputer.com/news/security/new-worm-like-sckit-malware-targets-msps-in-screenconnect-attacks/), 12 Nov 2026

On the Decster infrastructure:

- Group-IB, "Operation Fake Badge", 16 Dec 2026
- Cato Networks, report on SimpleHelp abuse, 3 Nov 2026
