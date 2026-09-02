# Better Desktop — A Vision Pro native ADR/VNC client
## by Cole McDonald

---

Better Desktop is a remote desktop (VNC) client for Apple Vision Pro. It connects to any VNC server on your local network — a Mac with Screen Sharing, a Linux machine with TigerVNC or x11vnc, or any other RFB server — and renders that remote desktop as a window in your room, so you can work from wherever you happen to be.

Featured on Macbreak Weekly ep. 1040 1 Sept 2026
"Look-to-mouse is a real gamechanger" - Jason Snell

# Better Desktop — User Guide

This guide covers installation, connecting to a server, controlling the remote desktop, managing connections, and troubleshooting.

---

## Contents

1. [Requirements](#requirements)
2. [How It Works](#how-it-works)
3. [First-Time Setup](#first-time-setup)
4. [Connecting to a Server](#connecting-to-a-server)
5. [Controlling the Remote Desktop](#controlling-the-remote-desktop)
6. [The Connection Bar](#the-connection-bar)
7. [Managing Your Servers](#managing-your-servers)
8. [Widget](#widget)
9. [Mousing Settings](#mousing-settings)
10. [Troubleshooting](#troubleshooting)
11. [FAQ](#faq)

---

## Requirements

- **Apple Vision Pro** running visionOS 1.0 or later.
- **A VNC server on the same local network.** macOS "Screen Sharing" works out of the box. Linux users can use TigerVNC, x11vnc, or any server that speaks the RFB protocol.
- Both the headset and the server should be on the same Wi-Fi (or the same network).

No account, subscription, or internet connection is required. Better Desktop connects directly to your own server over your local network — the connection never leaves your network.

---

## How It Works

Better Desktop uses the standard **RFB protocol** (the protocol VNC uses). It discovers VNC servers on your local network using **Bonjour** (mDNS), connects to one directly over TCP, and streams the remote screen to a mixed-reality window you can place anywhere in your space.

Key points:

- **Peer-to-peer only.** Traffic goes straight between your headset and the server you choose. There is no cloud relay, no account, and no third-party service.
- **Credentials stay local.** Your VNC username and password are sent only to the server you connect to. They are stored on-device (and can be pulled from the Apple Passwords app) and never transmitted anywhere else.
- **Nothing is collected.** There is no analytics, no crash reporting, and no telemetry. The App Privacy label is "We do not collect any data."

---

## First-Time Setup

1. Install Better Desktop on your Vision Pro from the App Store.
2. Open the app. You'll see the **server browser** — a list of VNC servers Better Desktop has discovered on your network (it may be empty until a server is running and reachable).
3. If you've saved servers before, they'll appear here too. If not, use **"Add Server"** (see below) or wait for Bonjour discovery to find one.

> **Permission note:** The app needs access to your local network to discover and connect to VNC servers. visionOS will prompt you the first time it needs this. Grant access to allow discovery to work.

---

## Connecting to a Server

There are two ways to connect: automatically (via discovery) or manually.

### Automatic — Bonjour discovery

1. Make sure the VNC server is running and on the same network as your headset.
2. Open Better Desktop. Servers broadcasting the VNC service (`_rfb._tcp`) appear in the browser automatically, usually within a few seconds.
3. Tap a server in the list.
4. When prompted, enter the server's **username and password**. You can either type them or tap **"Autofill from Passwords"** to pull saved credentials from the Apple Passwords app.
5. The remote desktop renders in a window. You're connected.

### Manual — Add a Server

Use this when a server doesn't show up in discovery, or to connect to a server on another network.

1. Tap **Add Server** (the **+** button in the server browser).
2. Enter the server's **address** in the form `IP-or-hostname:port`, for example `192.168.1.25:5900` or `macbook.local:5900`. The default VNC port is `5900`.
3. (Optional) Enter a **name** to remember it by, and credentials if required.
4. Save. The server now appears in your list and can be connected to any time.

> **Tip:** macOS Screen Sharing listens on port `5900` by default. If you've customized the port on your server, include it (e.g. `192.168.1.25:5901`).

---

## Controlling the Remote Desktop

Better Desktop translates your natural-hand gestures into mouse and keyboard actions on the remote machine.

| In the room | On the remote desktop |
|---|---|
| Look in a direction | Move the pointer there |
| Pinch and release | Left click |
| Pinch, hold, release | Right click / secondary action |
| Pinch and drag | Click-and-drag (select, move windows, scroll) |
| Two-hand pinch (hands moving together) | Zoom / magnifier lens |
| Two-hand gesture (hands apart, moving) | Pan / move the view |

### Magnifier lens

When you pinch and hold, a **circular zoom lens** follows your pointer, showing a 3× zoomed crop of the area under your cursor. This makes precise clicking on small UI elements (tiny buttons, menu items) much easier.

### Cursor rendering

You can choose whether the remote machine draws its own pointer or Better Desktop renders its cursor on top. This toggle lives in the **Mousing settings** panel (opened from the connection bar), not in the connection bar itself.

---

## The Connection Bar

When connected, a thin glass bar appears along the edge of the remote desktop window. From left to right it shows:

- **Server list toggle** — show or hide the server sidebar.
- **Server name** — which machine you're connected to.
- **Connection time & latency** — how long you've been connected and a live latency reading (ms, averaged over ~5 s). A high latency number means your Wi-Fi (not the app) is the bottleneck — a useful diagnostic when things feel sluggish.
- **Refresh** — re-send the full framebuffer from the server. Use this when the remote screen looks frozen or stale (for example, after briefly leaving the spatial environment). The icon spins while it's working.
- **Disconnect** — close the connection and return to the server browser.
- **Mousing options** — open the floating panel to tune gesture timing and cursor rendering (see below).

---

## Managing Your Servers

Your saved servers live in a **spatial sidebar** so you can switch between machines without disconnecting.

- **Add** a server with the **+** button (see "Manual — Add a Server" above).
- **Edit** a saved server's address, name, or credentials by selecting it in the sidebar.
- **Delete** a saved server you no longer use.
- **Switch** between connections — each connection keeps its own window, and multiple remote desktops can coexist in the same space, each in its own window.

Saved connections and preferences are stored on-device only. Deleting the app removes all stored data.

---

## Widget

A **Better Desktop widget** shows your saved and discovered servers and lets you connect with a tap. On Vision Pro it appears as a floating widget in your space (and in Standby), available in small, medium, and large sizes.

- Add it as a widget and pick which saved server the small size shows.
- Tap any server in the widget to connect immediately.
- The widget stays up to date with the servers you've saved in the app.

---

## Mousing Settings

A floating panel on the window's edge (opened from the connection bar) exposes advanced gesture tuning. Changes apply live and are remembered per launch. You don't need to touch these for normal use, but they're useful if your network, reflexes, or style differ from the defaults.

| Setting | What it does | Default |
|---|---|---|
| **Radial menu** | Show the action menu (right-click, etc.) when the pointer rests. Turn off for "two-handed only" control. | On |
| **Area indicator** | Draw a circle around the pinch point during the "hold to confirm" delay. Off hides it (gesture behavior unchanged). | Off |
| **Pinch grace delay** | How long a quick release after pinching still counts as a click. | 1.0 s |
| **Menu rest delay** | How long the pointer must be still before the radial menu appears. | 3.0 s |
| **Double-click gap** | The gap allowed between the two clicks of a double-click. | 0.09 s |
| **Hold safety delay** | Auto-release a held button after this long with no interaction (safety net). | 3.0 s |
| **Move reset distance** | How far the pointer can drift before a pinch stops counting as a click. | 12 pts |
| **Jump distance** | Pinch beyond this far from the cursor "teleports" the pointer there (a "jump move"), so you can then click elsewhere. | 44 pts |
| **Menu sizing** | Radius of the radial menu and its items. | 34 / 88 pts |

Tap **Reset to Defaults** to restore the factory settings.

> **Hardware mouse / trackpad:** If you connect a physical mouse or trackpad, Better Desktop forwards its pointer movement and clicks to the remote machine. The mousing panel shows whether a mouse/trackpad is currently active.

---

## Troubleshooting

**No servers appear in the browser.**
- Make sure the VNC server is running and broadcasting on the local network.
- Make sure the headset and server are on the **same Wi-Fi network**.
- Check the server's firewall allows VNC (default port **5900**) from your network.
- Try adding the server manually (see above).

**The server shows up but won't connect.**
- Verify the address and port (`hostname:port`, e.g. `192.168.1.25:5900`).
- Confirm the username and password are correct.
- On macOS, make sure "Screen Sharing" is enabled (System Settings → General → Sharing → Screen Sharing).

**Connection feels sluggish or laggy.**
- Watch the **latency indicator** in the connection bar. A high value means your Wi-Fi is the bottleneck, not the app.
- Move closer to the router, reduce interference, or get the headset closer to the router on the same network.

**Credentials won't autofill.**
- Make sure the server's username and password are saved in the **Apple Passwords app** on your iPhone/Mac.

**The connection drops.**
- Check the latency indicator — instability usually traces back to a weak or congested Wi-Fi signal.
- Ensure the server stays awake and its VNC service stays running during your session.

**The widget shows old connections.**
- The widget updates as you save/edit connections in the app. Re-add the widget if it hasn't refreshed.

---

## FAQ

**Is my data secure?**
Yes. Better Desktop connects directly to your own server over your local network. There is no account, no cloud relay, and nothing to subscribe to. It collects no data — no analytics, no telemetry, no third-party SDKs. Your VNC credentials go only to the server you choose.

**Can I connect to servers outside my home network?**
Better Desktop is designed for local-network use (Bonjour discovery + direct connection). To reach a server on another network, you'd need to add it manually with a reachable address (e.g. over a VPN you set up yourself). The app itself performs no relaying.

**Which servers are compatible?**
Any server that speaks the RFB protocol — macOS "Screen Sharing" (out of the box), TigerVNC, x11vnc, and similar.

**Can I run multiple remote desktops at once?**
Yes. Each connection opens its own window, and multiple remote desktops can coexist in the same space.

**Does it work with a physical mouse?**
Yes. Connect a mouse or trackpad and Better Desktop forwards its pointer movement and clicks to the remote machine.

---

## Support

For help, contact the developer at the support URL listed in the App Store. For the latest version of this guide, see the project's GitHub repository.
