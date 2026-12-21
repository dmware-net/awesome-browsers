# Awesome Browsers [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Web browsers, and where each of their parts comes from.

Almost every browser is assembled from someone else's parts. A browser that looks new is usually Chromium with a new shell, Firefox with different defaults, or the system WebKit wrapped in native UI. This list shows, for each browser, **what it inherits** and **what it builds itself**. That way you can see who actually controls the engine, the JavaScript VM, the network stack and the TLS library underneath.

Related lists:
- [Awesome JavaScript Engines](https://github.com/dmware-net/awesome-javascript-engines): the VMs listed in the JS column here.
- [Awesome Browser Engines](https://github.com/dmware-net/awesome-browser-engines): rendering engines and the libraries they are built from.
- [Awesome WebViews](https://github.com/dmware-net/awesome-webviews): web engines embedded in desktop and mobile apps.

## Contents

- [How to read this list](#how-to-read-this-list)
- [The three reference stacks](#the-three-reference-stacks)
- [Chromium-based browsers](#chromium-based-browsers)
  - [Major vendors](#major-vendors)
  - [Privacy, performance and compatibility forks](#privacy-performance-and-compatibility-forks)
  - [AI and agentic browsers](#ai-and-agentic-browsers)
  - [Regional browsers](#regional-browsers)
  - [Enterprise browsers](#enterprise-browsers)
  - [Browsers built on Qt WebEngine](#browsers-built-on-qt-webengine)
  - [Browsers built on Electron](#browsers-built-on-electron)
- [Firefox and Gecko-based browsers](#firefox-and-gecko-based-browsers)
  - [UXP and Goanna (Gecko forks)](#uxp-and-goanna-gecko-forks)
- [WebKit-based browsers](#webkit-based-browsers)
  - [Apple platforms](#apple-platforms)
  - [Linux (WebKitGTK and WPE)](#linux-webkitgtk-and-wpe)
  - [Other platforms](#other-platforms)
- [Browsers with their own engine](#browsers-with-their-own-engine)
- [Text and terminal browsers](#text-and-terminal-browsers)
- [Headless and automation browsers](#headless-and-automation-browsers)
- [Cloud and proxy browsers](#cloud-and-proxy-browsers)
- [Browsers in devices](#browsers-in-devices)
- [Mobile platform rules](#mobile-platform-rules)
- [Historical browsers](#historical-browsers)
- [Contributing](#contributing)

## How to read this list

Each table has the same four columns:

- **Built on**: the upstream project the browser takes its engine from.
- **Inherited**: what comes from that upstream largely unchanged.
- **Own or replaced**: what the browser's team writes, adds or swaps out.
- **Source**: the license, or *closed* if the browser itself is proprietary. An upstream may be open source even when the browser is not.

"Full Chromium stack" and "full Firefox stack" refer to the reference stacks in the next section.

## The three reference stacks

Nearly every desktop browser inherits one of these stacks.

| Layer | Chromium | Firefox | Safari (WebKit, Apple port) |
|---|---|---|---|
| HTML, DOM and layout | [Blink](https://www.chromium.org/blink/) (LayoutNG) | [Gecko](https://firefox-source-docs.mozilla.org/overview/gecko.html) | WebCore ([WebKit](https://webkit.org)) |
| CSS style engine | Blink | [Stylo](https://github.com/servo/stylo) (Rust, from Servo) | WebCore |
| JavaScript and WebAssembly | [V8](https://v8.dev) | [SpiderMonkey](https://spidermonkey.dev) | [JavaScriptCore](https://docs.webkit.org/Deep%20Dive/JSC/JavaScriptCore.html) |
| 2D graphics | [Skia](https://skia.org) | Skia (canvas) | Core Graphics |
| Compositing and GPU | cc and Viz, [ANGLE](https://chromium.googlesource.com/angle/angle) | [WebRender](https://github.com/servo/webrender) (Rust, from Servo) | Core Animation, Metal |
| WebGPU | [Dawn](https://dawn.googlesource.com/dawn) | [wgpu](https://github.com/gfx-rs/wgpu) (Rust) | WebKit's own, on Metal |
| Text shaping | [HarfBuzz](https://github.com/harfbuzz/harfbuzz) | HarfBuzz | Core Text |
| Networking | Chromium `//net`, QUIC from [QUICHE](https://github.com/google/quiche) | Necko, HTTP/3 from [neqo](https://github.com/mozilla/neqo) (Rust) | CFNetwork and Network.framework |
| TLS | [BoringSSL](https://boringssl.googlesource.com/boringssl/) | [NSS](https://firefox-source-docs.mozilla.org/security/nss/index.html) | Apple platform TLS |
| Media | [FFmpeg](https://ffmpeg.org), libvpx, [dav1d](https://code.videolan.org/videolan/dav1d) | FFmpeg, libvpx, dav1d | AVFoundation, VideoToolbox |
| Real-time media | [libwebrtc](https://webrtc.googlesource.com/src/) | libwebrtc | libwebrtc |
| DRM | Widevine (Google, closed) | Widevine CDM (Google, closed) | FairPlay (Apple, closed) |
| Built-in PDF viewer | [PDFium](https://pdfium.googlesource.com/pdfium/) | [PDF.js](https://github.com/mozilla/pdf.js) | PDFKit |
| Process sandbox | [Chromium sandbox](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/design/sandbox.md) | Firefox sandbox, plus [RLBox](https://rlbox.dev) for some libraries | Apple sandbox profiles |
| Browser UI | Views toolkit (C++) | HTML, CSS and JS front end | AppKit, UIKit, SwiftUI |
| Source | [chromium/chromium](https://github.com/chromium/chromium) (BSD-3-Clause) | [mozilla-firefox/firefox](https://github.com/mozilla-firefox/firefox) (MPL-2.0) | [WebKit/WebKit](https://github.com/WebKit/WebKit) (LGPL-2.1 and BSD); Safari UI closed |

Two consequences are easy to miss:

- **Firefox runs Servo code.** Its style engine and its renderer both came out of the Servo project.
- **The three stacks share parts.** Chromium, Firefox and WebKit all use libwebrtc, Chromium and Firefox both use HarfBuzz, Skia and dav1d, and Firefox builds Skia for its 2D canvas.

## Chromium-based browsers

All of these ship Blink, V8, Chromium `//net`, BoringSSL and Skia. On iOS and iPadOS, the same brands use Apple's WebKit instead; see [Mobile platform rules](#mobile-platform-rules).

### Major vendors

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [Google Chrome](https://www.google.com/chrome/) | Chromium | Full Chromium stack. | Google account sync, the Safe Browsing service, the Widevine CDM, licensed H.264 and AAC codecs, the auto-updater, Gemini in Chrome. | Closed; Chromium is BSD-3-Clause |
| [Chromium](https://www.chromium.org/Home/) | (upstream) | Defines the stack. | Unbranded builds have no Google services or proprietary codecs. | [BSD-3-Clause](https://github.com/chromium/chromium) |
| [Microsoft Edge](https://www.microsoft.com/edge) | Chromium | Full Chromium stack. | Microsoft account sync, SmartScreen instead of Safe Browsing, Copilot, PlayReady DRM next to Widevine, and an IE mode that embeds the legacy Trident (MSHTML) engine on Windows. | Closed |
| [Brave](https://brave.com) | Chromium | Full Chromium stack. Brave's changes live in a patch layer, [brave-core](https://github.com/brave/brave-core). | Shields content blocking built on [adblock-rust](https://github.com/brave/adblock-rust), private windows routed over Tor, Brave Search, the Leo assistant, Rewards, and a crypto wallet. | [MPL-2.0](https://github.com/brave/brave-browser) |
| [Vivaldi](https://vivaldi.com) | Chromium | Full Chromium stack. | The whole UI is a web app (JavaScript and React) running inside the browser, plus built-in mail, calendar and feed reader. Vivaldi publishes its Chromium changes; the UI is proprietary. | Partly open |
| [Opera](https://www.opera.com) | Chromium | Full Chromium stack. | Opera One UI, a built-in browser VPN (a proxy), the Aria assistant, an ad blocker and messenger sidebars. Opera GX and Opera Air are variants of the same shell. | Closed |
| [Samsung Internet](https://www.samsung.com/us/support/owners/app/samsung-internet) | Chromium | Full Chromium stack. | Samsung's own UI, Secret mode, Samsung Pass, and an API for content-blocker plugins. | Closed |
| [Yandex Browser](https://browser.yandex.com) | Chromium | Full Chromium stack. | Yandex services and the Alice assistant. | Closed |

### Privacy, performance and compatibility forks

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [ungoogled-chromium](https://github.com/ungoogled-software/ungoogled-chromium) | Chromium | Full Chromium stack. | Patches out Google integration and web services, and replaces Google domains in the source tree. | BSD-3-Clause |
| [Cromite](https://github.com/uazo/cromite) | Chromium | Full Chromium stack. Successor to Bromite. | Built-in ad blocking and anti-fingerprinting patches. Runs on Android, Windows and Linux. | GPL-3.0 |
| [Thorium](https://github.com/Alex313031/thorium) | Chromium | Full Chromium stack. | Compiler optimisations (SIMD-specific builds, LTO), and features Google dropped, such as JPEG XL decoding. | BSD-3-Clause |
| [Supermium](https://github.com/win32ss/supermium) | Chromium | Full Chromium stack. | Patches that let current Chromium run on Windows XP, Vista, 7 and 8, and restore older UI options. | BSD-3-Clause |
| [Iridium](https://iridiumbrowser.de) | Chromium | Full Chromium stack. | Privacy patches that reduce automatic connections to Google. | BSD-3-Clause |
| [Kiwi Browser](https://github.com/kiwibrowser/src.next) | Chromium | Full Chromium stack. | Desktop Chrome extensions on Android. Development has stopped. | BSD-3-Clause |
| [Wavebox](https://wavebox.io) | Chromium | Full Chromium stack. | A workspace shell that groups web apps, tabs and accounts. | Closed |
| [Ecosia](https://www.ecosia.org/browser) | Chromium on desktop and Android | Full Chromium stack. | Ecosia search and tree-planting features. The iOS app is a fork of [Firefox for iOS](https://github.com/mozilla-mobile/firefox-ios), so it runs on WebKit. | Closed on desktop |

### AI and agentic browsers

All of the browsers in this table run Chromium underneath. What they own is the shell and the agent that reads and acts on pages.

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [ChatGPT Atlas](https://chatgpt.com/atlas) | Chromium | Full Chromium stack, run as a separate process. OpenAI calls this architecture [OWL](https://openai.com/index/building-chatgpt-atlas/). | A native SwiftUI and AppKit app, ChatGPT in a sidebar, browser memories, and agent mode. | Closed |
| [Comet](https://www.perplexity.ai/comet) | Chromium | Full Chromium stack. | The Perplexity assistant and an agent that acts on pages. | Closed |
| [Dia](https://www.diabrowser.com) | Chromium | Full Chromium stack. | Native Swift UI and an assistant built into the address bar and tabs. From The Browser Company, now part of Atlassian. | Closed |
| [Arc](https://arc.net) | Chromium | Full Chromium stack. | A Swift UI with sidebar tabs and Spaces, also built in Swift on Windows. In maintenance mode since Dia launched. | Closed |
| [Opera Neon](https://www.operaneon.com) | Chromium | Full Chromium stack. | An agentic shell that runs tasks across tabs. Sold as a subscription. | Closed |
| [Microsoft Edge](https://www.microsoft.com/edge) Copilot Mode | Chromium | Same as Edge. | Copilot acts across open tabs. | Closed |

### Regional browsers

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [Naver Whale](https://whale.naver.com) | Chromium | Full Chromium stack. | Split-screen UI and Naver services (Korea). | Closed |
| [Cốc Cốc](https://coccoc.com) | Chromium | Full Chromium stack. | Vietnamese language tools and a media downloader. | Closed |
| [360 Secure Browser](https://browser.360.cn) | Chromium, with Trident | Full Chromium stack, plus Windows' Trident (MSHTML) engine. | A "dual-core" design that switches old sites to the IE engine. Several Chinese browsers work this way. | Closed |
| [QQ Browser](https://browser.qq.com) | Chromium | Full Chromium stack on desktop. Tencent's X5 kernel on Android is also derived from Chromium. | Tencent services. | Closed |
| [UC Browser](https://www.ucweb.com) | Chromium | UC's U4 engine on Android is derived from Chromium. | Data compression, downloads, and content feeds. | Closed |

### Enterprise browsers

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [Chrome Enterprise](https://chromeenterprise.google/browser/) | Chrome | Full Chromium stack. | Cloud policy management, data-loss prevention connectors, and reporting. | Closed |
| [Island](https://www.island.io) | Chromium | Full Chromium stack. | Policy, data-loss prevention and access controls applied inside the browser. | Closed |
| [Prisma Access Browser](https://www.paloaltonetworks.com/sase/prisma-access-browser) | Chromium | Full Chromium stack. Originally Talon. | Palo Alto Networks security controls. Can also run as an extension inside Chrome or Edge. | Closed |

### Browsers built on Qt WebEngine

[Qt WebEngine](https://doc.qt.io/qt-6/qtwebengine-index.html) packages Chromium's content layer (Blink, V8 and `//net`) as a Qt library. These browsers get the Chromium engine through Qt and use Qt for their UI.

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [qutebrowser](https://github.com/qutebrowser/qutebrowser) | Qt WebEngine (Chromium) | Blink, V8, Chromium networking. | A keyboard-driven, Vim-like UI written in Python with PyQt. | GPL-3.0 |
| [Falkon](https://www.falkon.org) | Qt WebEngine (Chromium) | Blink, V8, Chromium networking. | A Qt Widgets UI and the KDE project's plugins. | GPL-3.0 |
| [Konqueror](https://apps.kde.org/konqueror/) | Qt WebEngine (Chromium) | Blink, V8, Chromium networking. | KDE file manager integration. Konqueror's original engine, KHTML, was the code that Apple forked to create WebKit. | GPL-2.0 |
| [Otter Browser](https://github.com/OtterBrowser/otter-browser) | Qt WebEngine (Chromium) | Blink, V8, Chromium networking. Can also build against the older QtWebKit. | A Qt UI modelled on Opera 12. | GPL-3.0 |
| [Angelfish](https://apps.kde.org/angelfish/) | Qt WebEngine (Chromium) | Blink, V8, Chromium networking. | A Kirigami (QML) UI for Plasma Mobile and the desktop. | GPL-2.0 |
| [Dooble](https://textbrowser.github.io/dooble/) | Qt WebEngine (Chromium) | Blink, V8, Chromium networking. | A Qt UI with encrypted local profile storage. | BSD-3-Clause |

### Browsers built on Electron

[Electron](https://www.electronjs.org) bundles Chromium and Node.js. A browser built on it uses Electron's `<webview>` tag, or `WebContentsView`, for its tabs, and HTML and JavaScript for everything else.

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [Min](https://github.com/minbrowser/min) | Electron | Full Chromium stack and Node.js. | A minimal tab and task UI written in HTML and JavaScript, with built-in content blocking. | Apache-2.0 |

## Firefox and Gecko-based browsers

The full Firefox stack is Gecko, Stylo, SpiderMonkey, WebRender, Necko and NSS. Unlike Chromium forks, Gecko forks usually also inherit the browser UI, because Firefox's UI is written in the same tree as its engine.

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [Firefox](https://www.firefox.com) | (upstream) | Defines the stack on desktop. On Android: [GeckoView](https://mozilla.github.io/geckoview/) with [Android Components](https://github.com/mozilla-firefox/firefox/tree/main/mobile/android) and a Kotlin UI (codename Fenix). On iOS: WebKit with a [Swift UI](https://github.com/mozilla-mobile/firefox-ios). | Firefox ESR is the extended-support branch, and many forks track it. | [MPL-2.0](https://github.com/mozilla-firefox/firefox) |
| [Firefox Focus](https://www.firefox.com/en-US/browsers/mobile/focus/) | GeckoView on Android, WebKit on iOS | Engine only. | A single-tab private browser that erases history on close. Sold as Firefox Klar in some markets. | MPL-2.0 |
| [Tor Browser](https://www.torproject.org/download/) | Firefox ESR | Full Firefox stack. | Fingerprinting-resistance patches such as letterboxing, a bundled [Tor](https://gitlab.torproject.org/tpo/core/tor) client, and the NoScript extension. Available on desktop and Android. | [MPL-2.0](https://gitlab.torproject.org/tpo/applications/tor-browser) |
| [Mullvad Browser](https://mullvad.net/en/browser) | Tor Browser | Tor Browser's anti-fingerprinting changes. | Tor routing removed, so it can be used with a VPN or directly. Built together with the Tor Project. | [MPL-2.0](https://github.com/mullvad/mullvad-browser) |
| [LibreWolf](https://librewolf.net) | Firefox | Full Firefox stack. | Telemetry removed, hardened default preferences, and uBlock Origin bundled. | [MPL-2.0](https://codeberg.org/librewolf) |
| [Zen Browser](https://zen-browser.app) | Firefox | Full Firefox stack. | Vertical tabs, workspaces, split view and compact mode. | [MPL-2.0](https://github.com/zen-browser/desktop) |
| [Floorp](https://floorp.app) | Firefox | Full Firefox stack. | A customisable workspace and sidebar UI. Made in Japan. | [MPL-2.0](https://github.com/Floorp-Projects/Floorp) |
| [Waterfox](https://www.waterfox.net) | Firefox | Full Firefox stack. | Privacy defaults and no telemetry. Maintained by BrowserWorks. | [MPL-2.0](https://github.com/BrowserWorks/waterfox) |
| [GNU IceCat](https://www.gnu.org/software/gnuzilla/) | Firefox ESR | Full Firefox stack. | Non-free parts removed, and privacy extensions added, such as LibreJS. | MPL-2.0 and GPL |
| [Midori](https://astian.org/midori-browser/) | Floorp (Firefox) | Full Firefox stack. | Astian's UI. Versions before 11 were built on WebKitGTK. | MPL-2.0 |
| [SeaMonkey](https://www.seamonkey-project.org) | Gecko (older ESR code) | Gecko, SpiderMonkey, Necko, NSS. | The continuation of the Mozilla Suite: browser, mail client and HTML editor in one, with a XUL UI. | MPL-2.0 |
| [IronFox](https://github.com/ironfox-oss/IronFox) | Firefox for Android | GeckoView and Android Components. | Hardened configuration. Succeeds Mull, which has been discontinued. | MPL-2.0 |
| [Iceraven](https://github.com/fork-maintainers/iceraven-browser) | Firefox for Android | GeckoView and Android Components. | Allows more extensions and adds UI options. | MPL-2.0 |
| [Fennec F-Droid](https://f-droid.org/packages/org.mozilla.fennec_fdroid/) | Firefox for Android | Full Firefox for Android stack. | Rebuilt for F-Droid without proprietary parts. | MPL-2.0 |

### UXP and Goanna (Gecko forks)

[UXP](https://repo.palemoon.org/MoonchildProductions/UXP) forked Mozilla's platform in about 2017, before Firefox replaced XUL extensions and switched to Stylo and WebRender. Its engine is called Goanna.

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [Pale Moon](https://www.palemoon.org) | UXP | A forked SpiderMonkey, Necko and NSS. | The Goanna layout engine, maintained independently since the fork, and a XUL UI that still supports legacy XUL extensions. | MPL-2.0 |
| [Basilisk](https://www.basilisk-browser.org) | UXP | Same as Pale Moon. | A UI modelled on Firefox from around 2017. | MPL-2.0 |
| [K-Meleon](https://kmeleonbrowser.org) | Goanna (recent builds) | Goanna layout and the UXP platform. | A native Win32 UI and a macro system. | GPL-2.0 |

## WebKit-based browsers

WebKit is split into **ports**. Each port supplies its own graphics, networking and media backends, so two WebKit browsers can share WebCore and JavaScriptCore but nothing below them.

| WebKit port | Graphics | Networking and TLS | Media |
|---|---|---|---|
| Apple: macOS, iOS, visionOS | Core Graphics, Core Animation | CFNetwork, Network.framework | AVFoundation |
| [WebKitGTK](https://webkitgtk.org) (Linux desktop) | Skia (from 2.46; Cairo before) | [libsoup](https://gitlab.gnome.org/GNOME/libsoup), GnuTLS via glib-networking | [GStreamer](https://gstreamer.freedesktop.org) |
| [WPE WebKit](https://wpewebkit.org) (embedded Linux) | Skia | libsoup, GnuTLS | GStreamer |
| PlayStation (Sony) | Sony's own | Sony's own | Sony's own |
| [HaikuWebKit](https://github.com/haiku/haikuwebkit) (Haiku) | Haiku app_server | Haiku Services Kit | Haiku Media Kit |

### Apple platforms

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [Safari](https://www.apple.com/safari/) | WebKit (Apple port) | Defines the Apple stack. | Safari's UI, iCloud sync, Intelligent Tracking Prevention, and Private Relay. | Closed UI; [WebKit](https://github.com/WebKit/WebKit) is LGPL-2.1 and BSD |
| [Safari Technology Preview](https://developer.apple.com/safari/technology-preview/) | WebKit (Apple port) | The Apple stack, tracking WebKit's main branch. | A preview channel shipped every two weeks. | Closed UI |
| [Orion](https://kagi.com/orion/) | WebKit (system framework) | WebCore and JavaScriptCore. | Its own WebExtensions implementation, which runs many Chrome and Firefox extensions, and a native Swift UI. Made by Kagi; a Linux version built on WebKitGTK is in development. | Closed |
| [DuckDuckGo](https://duckduckgo.com/app) | The system web engine | macOS: WebKit through WKWebView. Windows: Chromium through [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). Mobile: the system WebViews. | Tracker blocking, the Fire button for clearing data, Duck Player, and email protection. A good example of one brand running on two engines. | [Apache-2.0](https://github.com/duckduckgo/apple-browsers) (Apple apps) |
| [SigmaOS](https://sigmaos.com) | WebKit (system framework) | WebCore and JavaScriptCore. | Workspaces and an AI assistant in a native macOS UI. | Closed |

### Linux (WebKitGTK and WPE)

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [GNOME Web (Epiphany)](https://apps.gnome.org/Epiphany/) | WebKitGTK | WebCore, JavaScriptCore, Skia, libsoup, GnuTLS and GStreamer. | A GTK 4 and libadwaita UI, and web-app mode. Epiphany used Gecko before 2009. | [GPL-3.0](https://gitlab.gnome.org/GNOME/epiphany) |
| [Luakit](https://github.com/luakit/luakit) | WebKitGTK | WebKitGTK stack. | A UI and configuration written in Lua. | GPL-3.0 |
| [vimb](https://github.com/fanglingsu/vimb) | WebKitGTK | WebKitGTK stack. | A modal, Vim-like UI. | GPL-3.0 |
| [surf](https://surf.suckless.org) | WebKitGTK | WebKitGTK stack. | A minimal single-window UI configured in C, from the suckless project. | MIT |
| [Nyxt](https://github.com/atlas-engineer/nyxt) | WebKitGTK; Electron in 4.x | The stack of the renderer it is built with. | A keyboard-driven UI written in Common Lisp. | BSD-3-Clause |
| [Cog](https://github.com/Igalia/cog) | WPE WebKit | WPE stack. | A small single-view launcher for kiosks and embedded devices, from Igalia. | MIT |

### Other platforms

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [WebPositive](https://www.haiku-os.org/docs/userguide/en/applications/webpositive.html) | HaikuWebKit | WebCore and JavaScriptCore. | Haiku's own WebKit port, which uses Haiku's Services Kit for networking and app_server for drawing, with a native Interface Kit UI. The default browser on [Haiku](https://www.haiku-os.org). | [MIT](https://github.com/haiku/haiku) (WebKit is LGPL and BSD) |

## Browsers with their own engine

These are the few browsers whose layout engine is not Blink, Gecko or WebKit. Most of them still borrow some parts, and the table shows which.

| Browser | Layout and DOM | CSS | JavaScript | Graphics and text | Network and TLS | UI | Source |
|---|---|---|---|---|---|---|---|
| [Ladybird](https://ladybird.org) | LibWeb (own, C++) | LibWeb (own) | LibJS (own) | Skia, HarfBuzz; WebGL through ANGLE | libcurl, OpenSSL | Qt on Linux, AppKit on macOS | [BSD-2-Clause](https://github.com/LadybirdBrowser/ladybird) |
| [Servo](https://servo.org) (servoshell) | Own, in Rust, with [Taffy](https://github.com/DioxusLabs/taffy) for flexbox and grid | Stylo (shared with Firefox) | SpiderMonkey, through [mozjs](https://github.com/servo/mozjs) | WebRender (shared with Firefox), HarfRust, FreeType, ICU4X | [hyper](https://hyper.rs), [rustls](https://github.com/rustls/rustls) | servoshell: egui and winit | [MPL-2.0](https://github.com/servo/servo) |
| [NetSurf](https://www.netsurf-browser.org) | Own (C), with the Hubbub parser and libdom | [LibCSS](https://www.netsurf-browser.org/projects/libcss/) (own) | Duktape (partial) | Supplied by each platform front end | libcurl, OpenSSL | Native front ends for GTK, RISC OS, AmigaOS, Haiku, Atari, Windows and a framebuffer | [GPL-2.0](https://github.com/netsurf-browser/netsurf) |
| [Dillo](https://dillo-browser.github.io) | Own (C and C++) | Own (a subset) | None | FLTK | Own HTTP client; OpenSSL or Mbed TLS | FLTK | [GPL-3.0](https://github.com/dillo-browser/dillo) |
| [Flow](https://www.ekioh.com/flow-browser/) | Own, with multithreaded layout | Own | SpiderMonkey | Own GPU renderer | Own | Embedded and set-top-box shells, Raspberry Pi | Closed (Ekioh) |
| [Chawan](https://chawan.net) | Own (Nim) | Own | QuickJS (fork) | Terminal cells, with sixel and Kitty graphics for images | Own | Terminal | [Public domain](https://git.sr.ht/~bptato/chawan) |
| [Gosub](https://github.com/gosub-io/gosub-engine) | Own (Rust) | Own | Pluggable | Pluggable | Own | In development | MIT |

Engine-only projects that do not ship a browser yet, such as Blitz, litehtml, Sciter and Ultralight, are covered in [Awesome Browser Engines](https://github.com/dmware-net/awesome-browser-engines).

## Text and terminal browsers

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [Lynx](https://lynx.invisible-island.net) | Own engine | OpenSSL or GnuTLS. | Text-only rendering with a curses or S-Lang UI. No JavaScript. The oldest browser still maintained (1992). | GPL-2.0 |
| [w3m](https://github.com/tats/w3m) | Own engine | OpenSSL. | Text rendering with table layout and inline images. No JavaScript. | MIT-style |
| [Links](http://links.twibright.com) | Own engine | OpenSSL. | Text mode, plus a graphics mode for X11, framebuffer and other targets. No JavaScript. | GPL-2.0 |
| [ELinks](https://github.com/rkd77/elinks) | Own engine | Optional JavaScript through SpiderMonkey, QuickJS or MuJS, and OpenSSL or GnuTLS. | Text rendering with tabs and scripting hooks. | GPL-2.0 |
| [edbrowse](https://github.com/edbrowse/edbrowse) | Own engine | JavaScript through QuickJS; networking through libcurl. | A line-oriented interface modelled on the `ed` editor, built for blind users. | GPL-2.0 |
| [Browsh](https://github.com/browsh-org/browsh) | Firefox (headless) | Full Firefox stack, which does the rendering. | A Go front end that draws the rendered page in the terminal. | LGPL-2.1 |
| [Carbonyl](https://github.com/fathyb/carbonyl) | Chromium | Full Chromium stack. | Rendering output redirected to terminal character cells, written in Rust. | BSD-3-Clause |

## Headless and automation browsers

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [Chrome for Testing and chrome-headless-shell](https://developer.chrome.com/blog/chrome-for-testing) | Chromium | Full Chromium stack. | Versioned builds for automation that do not auto-update. | BSD-3-Clause |
| [Playwright browsers](https://playwright.dev/docs/browsers) | Chromium, Firefox and WebKit | Each engine's own stack. | Firefox and WebKit builds carry Playwright's automation patches. Firefox uses a protocol called Juggler. | Apache-2.0 |
| [Lightpanda](https://github.com/lightpanda-io/browser) | Own (Zig) | V8 for JavaScript, [html5ever](https://github.com/servo/html5ever) (from Servo) for parsing, and libcurl for networking. | A DOM and runtime written in Zig. It does no rendering, and is aimed at AI agents and scraping. | AGPL-3.0 |
| [HtmlUnit](https://github.com/HtmlUnit/htmlunit) | Own (Java) | JavaScript through a fork of Rhino. | A browser simulation for Java tests, with no rendering. | Apache-2.0 |

## Cloud and proxy browsers

| Browser | Built on | Inherited | Own or replaced | Source |
|---|---|---|---|---|
| [Opera Mini](https://www.opera.com/mini) | Opera servers, plus the Android WebView | In extreme data-saving mode, pages are rendered on Opera's servers, an approach that started on Presto. Other modes use the system WebView. | OBML, a compressed page format sent to the phone. | Closed |
| [Puffin](https://www.puffin.com) | Chromium in the cloud | Pages run in Chromium on remote servers. | The client streams the rendered result. | Closed |
| [Amazon Silk](https://docs.aws.amazon.com/silk/latest/developerguide/introduction.html) | Chromium | Full Chromium stack. | The browser for Fire tablets and Fire TV. | Closed |

## Browsers in devices

| Device | Browser engine |
|---|---|
| PlayStation consoles | WebKit. Sony publishes its [WebKit source](https://doc.dl.playstation.net/doc/ps5-oss/). |
| Nintendo Switch | NetFront Browser NX, which is based on WebKit. |
| Xbox | Microsoft Edge (Chromium). |
| LG webOS TVs | Chromium (Blink), through the webOS web app manager. |
| Samsung Tizen TVs and watches | Chromium, through Samsung's Chromium-EFL port. |
| Steam client and Steam Big Picture | Chromium, through the [Chromium Embedded Framework](https://github.com/chromiumembedded/cef). |

## Mobile platform rules

- **iOS and iPadOS.** App Store rules require browsers to use WebKit. Chrome, Edge, Firefox, Brave, Opera and DuckDuckGo all run on WKWebView there, with only their UI and services ported. Apple allows other engines in the EU since iOS 17.4 under the [Digital Markets Act](https://developer.apple.com/support/alternative-browser-engines/), and in Japan under that country's smartphone competition law.
- **Android.** Any engine is allowed. Apps that show web content without bundling an engine use the [Android System WebView](https://developer.android.com/develop/ui/views/layout/webapps/webview), which is Chromium. GeckoView is Mozilla's embeddable alternative.

## Historical browsers

| Browser | Years | Engine | JavaScript | Notes |
|---|---|---|---|---|
| NCSA Mosaic | 1993–1997 | Own | None | Popularised inline images. Its code was licensed to Spyglass, which licensed it to Microsoft for Internet Explorer. |
| Netscape Navigator | 1994–2008 | Mozilla Classic (versions 1 to 4), then Gecko (6 to 9) | Mocha, which became SpiderMonkey | JavaScript was created for Navigator 2.0 in 1995. |
| Internet Explorer | 1995–2022 | Trident (MSHTML) | JScript; Chakra (`jscript9`) from IE9 | Trident still ships in Windows for Edge's IE mode. |
| Internet Explorer for Mac | 2000–2003 | Tasman | JScript | Tasman was a separate engine from Trident. |
| Opera, up to version 12 | 1995–2013 | Elektra, then Presto (from Opera 7 in 2003) | Linear A, Linear B, Futhark, then Carakan | Opera moved to Chromium in 2013. |
| Konqueror (KHTML era) | 2000–2016 | KHTML | KJS | Apple forked KHTML and KJS in 2001 to create WebKit. |
| OmniWeb | 1995–2014 | Own, then WebKit | Own, then JavaScriptCore | A NeXTSTEP-era browser that moved to WebKit. |
| iCab | 1999– | Own, then WebKit | InScript, then JavaScriptCore | |
| Camino | 2002–2013 | Gecko | SpiderMonkey | A Cocoa UI on Gecko for macOS. |
| Galeon | 2000–2008 | Gecko | SpiderMonkey | A GTK UI on Gecko. |
| Flock | 2005–2011 | Gecko, then Chromium | SpiderMonkey, then V8 | A social-media browser that switched engines. |
| Microsoft Edge Legacy | 2015–2021 | EdgeHTML (a fork of Trident) | Chakra, open-sourced as [ChakraCore](https://github.com/chakra-core/ChakraCore) | Replaced by Chromium-based Edge. |
| Midori (WebKitGTK era) | 2007–2019 | WebKitGTK | JavaScriptCore | Later moved to Gecko under Astian. |
| Bromite | 2018–2023 | Chromium | V8 | Ad blocking on Android. Succeeded by Cromite. |
| Mull | 2020–2024 | Gecko (Firefox for Android) | SpiderMonkey | Succeeded by IronFox. |
| [Beaker Browser](https://github.com/beakerbrowser/beaker) | 2016–2022 | Electron (Chromium) | V8 | A peer-to-peer browser built on Hypercore. |
| [PhantomJS](https://github.com/ariya/phantomjs) | 2011–2018 | QtWebKit | JavaScriptCore | The first popular headless browser. |
| Amaya | 1996–2012 | Own | None | The W3C's combined browser and editor. |
| HotJava | 1997–1999 | Own (Java) | None | Sun's browser written in Java. |
| Arachne | 1996–2008 | Own | None | A graphical browser for DOS. |

## Contributing

Contributions are welcome; read the [contribution guidelines](contributing.md) first. Every browser entry must say what it inherits and from where. If you cannot source a claim, leave that cell out rather than guess.

---

Curated by [DMWare](https://dmware.net). Released under [CC0](LICENSE).
