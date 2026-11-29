# Universal VPN Monitor (uvpn)

## Your VPN says "Connected." You both know it's faking.

It's late. You've rebooted both ends, re-typed the pre-shared key, and whispered things to your firewall you'd never repeat. Three days of giving it everything, and what do you get? A smug little icon and *nothing on the other side*.

You deserve better than "Connected."

You deserve something that pays attention. Something that notices when things go quiet, asks the right questions, and doesn't make you explain the whole story twice. It doesn't guess. It doesn't fake it. It takes its time with every layer, then looks you in the eye and tells you exactly where it hurts: your internet, their internet, stale DDNS, the VPN client, or the path through the tunnel.

And it never touches your VPN. uvpn just watches, closely, and tells you the truth.

Go ahead. Let it show you what you've been missing.

**Connected on screen is not the same as reachable for work.**

### 👉 [Read what happened](#the-afternoon-everyone-remembers) · [Take me to the install](#your-first-night-together) · [Tempt me with what's new](#new-since-spring-go-on-look)

---

## The afternoon everyone remembers

It was a Tuesday that should have been ordinary.

By 1:40, **Maya** had twenty minutes until a client demo, a **MacBook** on her kitchen table and **GlobalProtect** glowing green in the menu bar. The project share gave her nothing but a spinning beachball. She disconnected. Reconnected. Rebooted. Bit her lip and did it all again. Green, green, green. *Nothing.*

<p align="center"><img src="docs/assets/story/maya-connected.svg" width="360" alt="VPN says Connected while the file share keeps loading"></p>

By midnight she was still wound tight, and she took it to a public forum for remote workers.

<p align="center"><img src="docs/assets/story/forum-wound-tight.svg" width="360" alt="maya_ships_it: It says Connected. It has said Connected all day. I am wound SO tight. 😮‍💨 I don&#x27;t want sympathy. I want someone who knows what they&#x27;re doing."></p>

The reply took eleven minutes. She counted.

> **alex.freelance:** Two clients, two VPNs, one Mac. FortiClient and Pulse take turns leaving me hanging. I know that exact green. (In person I'd have nodded and left. Lucky you, this is a text box.)

Maya sat up a little. Down the thread, **Jordan**, a grad student on Ubuntu, typed something about Pulse, deleted it and went back to hovering. And **Sam**, the one "network person" at a twelve-person company, had stopped pretending to do anything but watch.

> **sam_is_the_noc:** Don't mind me. I'm pinning this. Alex, she asked you a question. Maya, tell them everything. *Slowly.* I came here to fix my own VPN, but my evenings have been very open since the paperwork cleared.

Three people, one thread, and a director nobody had hired.

> **maya_ships_it:** My group chat said "have you tried turning it off and on" and went back to brunch. You know that green. Good. Tell me what you do about it.
>
> **alex.freelance:** I used to just suffer. Quietly. Usually near a door.

Then the little dots. Then nothing. Then the dots again.

> **maya_ships_it:** I didn't say you could stop.
>
> **alex.freelance:** Oh, I like instructions. Very clear. Thank you.
>
> **maya_ships_it:** You're *welcome*. 😏
>
> **alex.freelance:** For the instructions, yes. Anyway: uvpn. But I'm not going to rush it. You've had a long enough day without someone skipping to the end.
>
> **sam_is_the_noc:** Oh, that's good. Keep going.

### First, what's under the covers

> **alex.freelance:** Underneath it all is the **engine**. You never see it, and it does all the work. It pings the machine you want, checks your own internet and the far side's, and looks up their DNS name.
>
> **maya_ships_it:** All that? Every time? I had nine tabs open. Now I have one. Keep going.
>
> **alex.freelance:** Every time. Then there are the **adapters**. Each one knows how to talk to a particular VPN client. Yours is `globalprotect`, and you have to say so. Leave it on `auto` and it only checks what it can reach.
>
<p align="center"><img src="docs/assets/story/forum-client.svg" width="360" alt="maya_ships_it: So it asks my client how it&#x27;s doing... Does my client get a say? It&#x27;s been very pleased with itself. 😏 alex.freelance: It gets to talk. Then uvpn checks whether it was telling the truth. 🕵️ maya_ships_it: And if it&#x27;s been faking? 👀 alex.freelance: Then you get a diagnosis. One name for what&#x27;s wrong."></p>

> **alex.freelance:** It writes it all down in a little file called `state.json`. Pillow talk.

Maya pulled the laptop closer. Jordan pulled a chair closer.

> **alex.freelance:** Before the first real check, run `uvpn preflight`. It makes sure the tools and settings it needs are there.
>
> **maya_ships_it:** So you like to be prepared. I've got a whole drawer of things that promised to relieve tension. None of them run a preflight.
>
> **alex.freelance:** A drawer of network tools? Nice. I like to be asked back.
>
> **maya_ships_it:** ...Sure. Network tools.
>
> **sam_is_the_noc:** She did. I saw. Jordan, you're awfully quiet.
>
> **jordan.thesis:** Just taking notes.

### Then, what lights everyone up

> **alex.freelance:** The **command line** is for people who like to be hands-on. There's a **terminal menu** too. But the **menu bar app**? That's the one that lights everybody up.
>
> **maya_ships_it:** Lights up how?
>
> **alex.freelance:** One little dot. Green: all good. Yellow: something's off. Red: it's failed three checks running, by default. Gray: it can't tell yet. Click it and it shows you why, and what to try next.
>
<p align="center"><img src="docs/assets/story/forum-right-button.svg" width="360" alt="maya_ships_it: Does it fix anything? alex.freelance: No. It shows you where to put your hands. 🖐️ The right button is Run check. 🔘 alex.freelance: And I&#x27;ll show you where to double-click: your config.json, so you can tell it exactly what you want. 🖱️🖱️ maya_ships_it: Say &#x27;right button&#x27; again. Slower. 🫠"></p>

Maya read it twice. She shifted in her chair, pushed up her sleeves and found that the kitchen had become unreasonably warm. All day wound tight, and here was someone who knew *exactly* which button.

Alex was on an iPhone, away from the desk, and admitted uvpn doesn't run there. It lives on the Mac or Linux box carrying the tunnel. Which meant Alex could describe it all night and touch none of it. Maya's was right in front of her.

### Finally

She installed it. Preflight first; she'd been told. She entered the file server's address, opened the menu bar app and let the cursor hover over **Run check** longer than strictly necessary.

Click.

<p align="center"><img src="docs/assets/story/maya-uvpn-menubar.svg" width="360" alt="The uvpn menu bar app lights up yellow with VPN_NEGOTIATION_FAILED"></p>

The dot blushed yellow. `VPN_NEGOTIATION_FAILED`. Her client said yes. The file server never heard a thing. She ran it again, and again, and on the third try the dot went red. She posted a screenshot. The thread went very quiet.

So why was she still wound tight?

Because now she knew *where*. Something between "connected" and her work wasn't going through, probably a route, and the route wasn't hers to touch. IT wouldn't be in until eight. She had sent them the result, and now there was nothing to do but sit up with an answer *this close*.

> **maya_ships_it:** I'm fine. Totally relaxed. I just have all night, and a thing for people who can tell me what's going on underneath. That was a hint. I'm telling you because hints never work for me.
>
> **maya_ships_it:** Jordan. You've typed and deleted four times. I can see the dots.

Jordan read that three times.

> **jordan.thesis:** I have a Pulse problem.
>
> **maya_ships_it:** Is *that* what we're calling it? 😏 Because I am *interested*. Very. I want all of it, from the first symptom, and don't you dare skip to the end. 👀
>
> **jordan.thesis:** Sure. I can attach the log.

Jordan had not picked up a thing. They never did. Maya felt the old, familiar slump coming.

> **sam_is_the_noc:** Jordan. She is not asking for the log.
>
> **jordan.thesis:** ...Oh.
>
> **jordan.thesis:** *Oh.*

Nobody had ever translated for her before. Maya's pulse did something that had nothing to do with Ivanti.

> **maya_ships_it:** How long have you been sitting on it?
>
> **jordan.thesis:** Three days.
>
> **maya_ships_it:** Then you've waited long enough. Talk. They can all watch.

Two of them paying attention, and a third in the back row. For once, more than one at a time sounded like exactly enough.

Alex, who had done all that explaining, started a reply, deleted it and started another.

<p align="center"><img src="docs/assets/story/forum-up.svg" width="360" alt="maya_ships_it: Who&#x27;s still up? 👀 jordan.thesis: Up. Very. ⬆️ alex.freelance: I&#x27;ve been up since you said GlobalProtect. ☕ maya_ships_it: Good. Stay up. I&#x27;m not done with either of you. 😌 jordan.thesis: I can stay up as long as the ticket takes. alex.freelance: My tunnel has better uptime. ⬆️ maya_ships_it: Prove it. One at a time. 💅 sam_is_the_noc: Don&#x27;t mind me. 🍿"></p>

Jordan ran uvpn right there, set to `pulse`, with the lab machine as the target. Then he shared: the whole install, the settings, the diagnosis, line by line. His client claimed one thing and the lab answered another. He didn't skip a step. Maya made him repeat one. He didn't seem to mind. By the end he had passed the link to his entire lab group and had somewhere new to look: a **Trusted Server** entry on his rebuilt laptop.

> **alex.freelance:** I taught her that.
>
> **maya_ships_it:** You did. Beautifully. He brought a sequel.
>
> **alex.freelance:** I have a second client, you know.
>
> **maya_ships_it:** *Now* you tell me.

Nobody logged off.

### Meanwhile, Sam

Sam had arranged all of this: a pin here, a "don't stop there" there, one well-timed poke at Jordan. Sam had also doubted every word, and Sam's two offices run on UniFi gateways. So Alex pointed to the other half of the family.

> **alex.freelance:** You've watched enough. For you, **Tunnel Monitor**. Same repository, different animal. It has its own worker under the covers, checking every five minutes, with a menu bar app on top.

Sam installed it on the office Mac, added its small companion to the gateway, gave them a few checks and looked up:

<p align="center"><img src="docs/assets/story/sam-tunnel-down.svg" width="360" alt="Tunnel Monitor shows DOWN: DDNS drift, while the gateway says UP"></p>

Red. The gateway still swore everything was UP. (*They always do.*) But the Mac knew better, and it pointed straight at **DDNS drift**: the remote router had a new address, and the old record was still pointing at an ex.

Sam updated the record, ran **Force Check** and held one long breath.

<p align="center"><img src="docs/assets/story/sam-tunnel-up.svg" width="360" alt="Tunnel Monitor shows UP and healthy"></p>

Green. The kind you can believe.

> **sam_is_the_noc:** Oh. *Oh.* All right, now I get why you three were carrying on.
>
> **maya_ships_it:** Enjoy being watched?
>
> **sam_is_the_noc:** I prefer directing.

### The morning after

IT had written back: a **split-tunnel** change made last month. Maya's routes had never been invited.

> **maya_ships_it:** It was the routes. I could kiss you. Both of you.
>
> **alex.freelance:** Buy us coffee first.
>
> **jordan.thesis:** Mine was the Trusted Server entry. I may have yelled.
>
> **maya_ships_it:** Coffee's at 9. All three. I'm picking the place. Don't be late.
>
> **alex.freelance:** Yes, ma'am.
>
> **jordan.thesis:** Already setting an alarm.
>
> **sam_is_the_noc:** You know the whole thread can see you.
>
> **maya_ships_it:** You made sure of it.

Sam pinned that one too.

*A story about consenting adults and very real kinds of trouble. [Here's what's fact](#real-situations-vs-product-facts).*

---

## What Maya found

| The piece | What it does |
|---|---|
| **Engine** (`MonitorEngine`) | Under the covers: runs the probes, picks the diagnosis, writes `state.json` |
| **Adapters** | Ask your particular VPN client for its status |
| **CLI and terminal menu** | `uvpn` and `uvpn-tui`, for the hands-on |
| **Menu bar app** (macOS) / **Linux GUI** | Shows the result; the Mac dot lights green, yellow, red or gray |
| **Scheduler** | LaunchAgent or systemd timer, to [keep checking](docs/deploy/scheduling.md) |

None of them failed at technology. They failed at **visibility**: the gap between *the VPN client thinks it is fine* and *the work you need to do is actually reachable*.

**Universal VPN Monitor** lives in that gap. On **Linux and macOS**, as often as you schedule it, it asks two intimate little questions:

1. What does your **VPN control plane** say? (FortiClient, GlobalProtect, Pulse, Cisco Secure Client, OpenVPN, WireGuard, strongSwan, when installed.)
2. Can you still **reach** the one you're after?

When the answers disagree, uvpn names the mismatch (`VPN_NEGOTIATION_FAILED`, `DDNS_DRIFT`, `REMOTE_INTERNET_DOWN` and others), so your next move is obvious.

**Promise:** know which kind of broken you have before you burn an hour fixing the wrong layer.

And it's comfortable wherever you like it: **CLI**, **universal terminal**, **Linux GUI** (GTK4 + tkinter fallback) or **macOS Swift GUI** (Liquid Glass on macOS 26), all powered by one Python **MonitorEngine** + **MonitorAPI**.

---

## Your first night together

You've read about it long enough. Take it home, and tell it exactly what you want.

```bash
git clone https://github.com/roto31/Tunnel-Monitor---Universal.git
cd Tunnel-Monitor---Universal
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
uvpn init-config
# Now edit ~/.config/uvpn/config.json: set vpn_type (auto means reachability only)
# and remote_lan_ip, remote_wan_ip, remote_ddns for the site you need to reach
uvpn preflight && uvpn check
uvpn statistics && uvpn diagnostics
bash scripts/uvpn-tui
```

**Light up your menu bar** (macOS 14+, needs Apple's Swift tools). Run from the same folder:

```bash
sudo ln -sf "$PWD/.venv/bin/uvpn" /usr/local/bin/uvpn
swift run -c release --package-path src/gui-macos/UniversalVPNMonitor
```

## Find your match

Everybody has a type. What are you working with?

| You have... | You want | Make it yours |
|---|---|---|
| Almost any VPN: OpenVPN, WireGuard, IPsec/IKEv2, Cisco, FortiClient, GlobalProtect, Pulse/Ivanti | **uvpn**, the one that gets along with everybody (Linux and macOS) | [Your first night](#your-first-night-together) |
| A site-to-site VPN between UniFi gateways, and a Mac (macOS 14+) on the local network | **Tunnel Monitor 1.7.0**, the good-looking one in your menu bar | [Download the signed `.pkg`](https://github.com/roto31/Tunnel-Monitor---Universal/releases/tag/tunnel-monitor-v1.7.0) · [Setup guide](legacy/Public/docs/tunnel-monitor/README.md) |

Tunnel Monitor lives in [`legacy/Public/`](legacy/Public/README.md), this repository's bash line. **The new features below belong to it, not to the Python `uvpn` tool.**

---

## New since spring (go on, look)

If your trouble runs between two UniFi sites, lean in. This is where it gets interesting.

### 😏 A confession about our releases

I've had a few. Each one was lovely at the time. Each one was *just not good enough*.

- **1.3.0** could pick your tunnel up off the floor. Very attentive. I still wanted more.
- **1.3.1** finally let you test SSH from the menu without being turned away. Better. Not enough.
- **1.4.0** noticed where your traffic was really going at night. Close...
- **1.5.0** did the setup on the far end for you. I nearly settled down.
- **1.6.0** wanted to talk about speed. It never even got its own release.
- **1.7.0**? Come closer. This one notices when something else is stealing your route.

Is it *the one*? Ask me after the next release.

### 🔥 The one on my arm: 1.7.0
**Caught in the act** ([release notes](https://github.com/roto31/UniFi-Tunnel-Monitor/blob/v1.7.0/docs/release-notes/v1.7.0.md)). If the tunnel check fails and your Mac is sending that traffic through some *other* VPN, a banner and the menu tell you (`TARGET_ROUTED_VIA_VPN`).

**Keeps up when they move.** Point `REMOTE_WAN_IP_FILE` at a file your own updater writes, and the monitor reads the far side's current public IPv4 from it. No file, no drama: it falls back to `REMOTE_WAN_IP`.

### 💨 Fast, if you like that
**VPN speed card** ([from 1.6.0](https://github.com/roto31/UniFi-Tunnel-Monitor/blob/v1.7.0/docs/release-notes/v1.6.0.md), included in 1.7.0). Down, up, round trip and when it was measured, plus **Run speed test now**. It only appears once you've installed an optional speed check on the Mac. It never changes your traffic light.

### 💚 It makes the first move
**[Self-healing](legacy/Public/docs/self-healing.md)** (1.3.0). Your IPsec tunnel drops at 3 a.m. The gateway can bring the interface back, reload, and reconnect *before* it ever sends the DOWN email. You stay under the covers.

And it knows its limits: attempt budget, cooldown, daily cap, dry-run mode. **It does nothing until you say yes.**

### 👀 It sees what the others miss
**[Spoke policy-route card](legacy/Public/docs/spoke-monitoring.md)** (1.4.0). Pings pass. Everything's green. Meanwhile the remote site's traffic is slipping out through its local internet. Now your menu turns yellow and whispers, *"You'll want to see this."*

Aren't you a little curious how long yours has been doing that?

### ✨ One click. That's the whole routine.
**Install Checker** (1.5.0). Choose it from the menu and your Mac sets up the route checker on the far-side gateway over SSH, checking every 5 minutes. **Spoke SSH Test** confirms you two are connecting.

### 📖 It's been there. It gets you.
**[Five real IPsec failure modes](legacy/Public/docs/troubleshooting.md)**, written up: a tunnel interface stuck DOWN, `NO_PROPOSAL_CHOSEN` after a reboot, ISP modem DMZ and security settings, firmware that only has the `ipsec` command, and problems that stack on each other. Three days into your logs? **Start here.**

### 😌 Smooth where it counts
- **Signed, notarized, and stapled.** It shows up with ID.
- **Remembers your custom settings** when you press Save in Setup.
- **SSH Test works right from the menu** (it asks for your admin password).
- **No more false "Down for..." text** on a healthy tunnel with an advisory.
- **Speaks your protocol:** diagnostics show OpenVPN or IPsec status to match your link.

---

## Already together? Treat yourselves to 1.7.0

**Hey, you. Yes, you with the older 1.x install.** You've had a good run. Your green dot tells you the tunnel answers. Wouldn't you love to know the far side is *actually using it*?

1. **Install [`Tunnel-Monitor-1.7.0.pkg`](https://github.com/roto31/Tunnel-Monitor---Universal/releases/tag/tunnel-monitor-v1.7.0)** over the top. It keeps `config.env` and `state.json` (a backup is still smart).
2. **Turn on the spoke check** and let it show you what it sees.
3. **Ready for self-healing?** It runs on the gateway, so follow the [rollout steps](legacy/Public/docs/self-healing.md#rollout). Start with a dry run.

The spoke check and self-healing are **off by default**. You set the pace.

*Running the 2.0.x app? That's a separate, older release line, no longer marked "Latest." Don't treat 1.7.0 as a drop-in upgrade for it.*

**So what's it going to be: another night of guessing, or [a quick setup and a real answer](#your-first-night-together)?**

---

## Real situations vs product facts

Before you get serious, the honest part. The forum story is a **realistic composite**, not one incident report or real user posts. Technical claims below are what uvpn is built for.

| Situation | Status |
|-----------|--------|
| Split tunnel: “connected” UI while some subnets are unreachable | **Common** — often surfaces as `VPN_NEGOTIATION_FAILED` |
| Pulse on Linux: policy / Trusted Server gaps after image rebuild | **Documented** — [Pulse guide](docs/vpn-solutions/pulse-ivanti.md) |
| Remote site WAN changes; DDNS no longer matches config | **Checked** — `DDNS_DRIFT` |
| uvpn on iOS or inside the iOS VPN stack | **Not shipped** — monitor from macOS/Linux on the same path |
| uvpn opens firewall tickets or replaces vendor support | **No** — it narrows diagnosis; you still fix the site |

Full voice guide for contributors: [docs/brand/narrative-and-voice.md](docs/brand/narrative-and-voice.md)

> **Version note:** `0.2.0` was a development pre-release. **1.0.0** is the first production release — enterprise adapters (Fortinet, GlobalProtect, Pulse) are fixture-validated against vendor documentation, and scheduling unit files ship under `src/deploy/`.

## Repository structure

*Go ahead, look under the covers.*

```
src/
  uvpn/           Core engine, adapters, MonitorAPI
  cli/            Shell CLI (uvpn)
  terminal-app/   Universal terminal menu (uvpn-tui)
  gui-linux/      GTK4 + tkinter fallback
  gui-macos/      Swift menu bar app
  deploy/         systemd timer + LaunchAgent installers
docs/
  architecture/   System design, Mermaid diagrams, cited research
  platform-linux/ platform-macos/
  vpn-solutions/  Per-VPN guides with source citations
legacy/           Archived bash monitor (not Universal product)
```

## Supported VPN adapters

*It isn't picky. Here's who it gets along with.*

| vpn_type | Status | Guide |
|----------|--------|-------|
| `generic` | Production | Any routed P2P VPN |
| `openvpn` | Production | [docs/vpn-solutions/openvpn.md](docs/vpn-solutions/openvpn.md) |
| `wireguard` | Production | [docs/vpn-solutions/wireguard.md](docs/vpn-solutions/wireguard.md) |
| `ipsec` / `ikev2` | Production | [docs/vpn-solutions/ipsec-ikev2.md](docs/vpn-solutions/ipsec-ikev2.md) |
| `cisco_anyconnect` | Production | [docs/vpn-solutions/cisco-anyconnect.md](docs/vpn-solutions/cisco-anyconnect.md) |
| `fortinet` | Production (fixture-validated) | [docs/vpn-solutions/fortinet-forticlient.md](docs/vpn-solutions/fortinet-forticlient.md) |
| `globalprotect` | Production (fixture-validated) | [docs/vpn-solutions/palo-alto-globalprotect.md](docs/vpn-solutions/palo-alto-globalprotect.md) |
| `pulse` | Production (CLI + fixtures) | [docs/vpn-solutions/pulse-ivanti.md](docs/vpn-solutions/pulse-ivanti.md) |

## Optional status portal (private network)

*For when you can't stop checking on each other. Private network only.*

Read-only **uvpn-statusd** (FastAPI) for phone/browser status on LAN or Tailscale — `pip install -e ".[portal]"`. Not enabled by default.

- **Install:** [docs/deploy/status-portal.md](docs/deploy/status-portal.md)
- **NIST architecture** (CSF 2.0, SP 800-53 Moderate, SP 800-52 TLS): [docs/security/nist-portal-architecture.md](docs/security/nist-portal-architecture.md)
- **Threat model & audit:** [docs/security/threat-model.md](docs/security/threat-model.md), [docs/security/verification.md](docs/security/verification.md)

## Documentation

*Want to know everything about it? Go as deep as you like.*

- [Architecture](docs/architecture/system-design.md) — all Mermaid diagrams
- [Platform API](docs/architecture/platform-abstraction.md)
- [Scheduling](docs/deploy/scheduling.md) — systemd + LaunchAgent
- [Status portal](docs/deploy/status-portal.md) — optional `uvpn-statusd` (private overlay)
- [Security](docs/security/README.md) — NIST-aligned portal hardening · [Security policy](SECURITY.md)
- [Adapter version matrix](docs/architecture/adapter-version-matrix.md)
- [Plugin guide](docs/architecture/plugin-adapters.md)
- [VPN research (cited)](docs/architecture/research-vpn-platforms.md)
- [Wiki](https://github.com/roto31/Tunnel-Monitor---Universal/wiki)

## CLI capabilities

*Learn what to say, and it answers.*

| Command | Capability |
|---------|------------|
| `check` | Full monitoring cycle |
| `status` | Connection status |
| `statistics` | Probe + adapter metrics |
| `logs` | Recent VPN log lines |
| `diagnostics` | Diagnosis + runbook JSON |
| `explain` | Human-readable runbook |
| `preflight` | Dependency and config checks |
| `adapters` | List registered VPN adapters |

Legacy bash stack: [legacy/README.md](legacy/README.md)
