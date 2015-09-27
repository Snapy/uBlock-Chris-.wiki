Welcome to my uBlock Origin Wiki !

-
Install from web stores ([Chrome](https://chrome.google.com/webstore/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm)<sup>[1](#1)</sup>, [Opera](https://addons.opera.com/extensions/details/ublock/), [Firefox](https://addons.mozilla.org/firefox/addon/ublock-origin/)<sup>[2](#2)</sup> [24+] ; [answer to web store reviews where appropriate](/gorhill/uBlock/wiki/My-answers-to-web-store-reviews-where-appropriate)) or if you don't care visiting proprietary web stores, install [manually] (/gorhill/uBlock/tree/master/dist#install). To file for issues/bugs/suggestions, read [the guidelines] (/gorhill/uBlock/blob/master/CONTRIBUTING.md#submitting-issues).

***

- Quick guides :
  - [The popup user interface](/gorhill/uBlock/wiki/Quick-guide:-popup-user-interface)
  - Dashboard
    - [_Settings_](/gorhill/uBlock/wiki/Dashboard:-Settings) pane
    - [_3rd-party_ filters](/gorhill/uBlock/wiki/Dashboard:-3rd-party-filters) pane
      - [Filter lists from around the web](/gorhill/uBlock/wiki/Filter-lists-from-around-the-web)
    - My filters pane (TODO)
    - My rules pane (TODO)
    - _Whitelist_ pane (TODO)
    - [Settings : importing from/exporting to cloud storage](/gorhill/uBlock/wiki/Cloud-storage)
  - [Blocking mode](/gorhill/uBlock/wiki/Blocking-mode)
    - [Very easy mode](/gorhill/uBlock/wiki/Blocking-mode:-very-easy-mode)
    - [Easy mode](/gorhill/uBlock/wiki/Blocking-mode:-easy-mode) (default)
      - [Easy mode + enhanced security/privacy](/gorhill/uBlock/wiki/Dynamic-filtering:-Benefits-of-blocking-3rd-party-iframe-tags) or why you should block 3rd party iframes
    - [Medium mode](/gorhill/uBlock/wiki/Blocking-mode:-medium-mode) (optimal for advanced users)
    - [Hard mode](/gorhill/uBlock/wiki/Blocking-mode:-hard-mode)
    - [Nightmare mode](/gorhill/uBlock/wiki/Blocking-mode:-nightmare-mode)
  - [Element picker] (/gorhill/uBlock/wiki/Element-picker)
  - [How to whitelist a web site](/gorhill/uBlock/wiki/How-to-whitelist-a-web-site)
  - [Filter syntax extensions](/gorhill/uBlock/wiki/Filter-syntax-extensions)
  - The [Logger](/gorhill/uMatrix/wiki/Logger) (see also "[The network request logger] (/gorhill/uBlock/wiki/The-network-request-logger)")
    - [Dynamic URL filtering](/gorhill/uBlock/wiki/Dynamic-URL-filtering)
  - Advanced features<sup>[3](#3)</sup>
    - [[Dynamic filtering|Dynamic-filtering]]
    - [Manually editing per site switches](/gorhill/uBlock/wiki/Manually-editing-per-site-switches)
  - [Using uBlock with uMatrix](/gorhill/uMatrix/wiki/Using-uBlock-with-uMatrix)
- FAQ
  - [[General F.A.Q|F.A.Q]]
  - [Does uBlock block ads or just hide them?](/gorhill/uBlock/wiki/Does-uBlock-block-ads-or-just-hide-them%3F)
    - [Overview of uBlock's network filtering engine](/gorhill/uBlock/wiki/Overview-of-uBlock's-network-filtering-engine)
  - About the required permissions in Chromium
    - Can you trust uBlock?
  - Privacy policy
- About...
  - [Change log](/gorhill/uBlock/releases) ( [Pre-fork: 0.9.3.0 - 0.2.0.0](/chrisaljoudi/uBlock/releases) / [[Pre-fork: 0.1.4.8 and less|Change-log]])
  - [Privacy stuff](/snapy/uBlock/wiki/Privacy-stuff) (see also [Privacy friendly Chromium settings](/gorhill/uMatrix/wiki/Privacy-friendly-Chromium-settings))
  - [About "This other extension reports more stuff blocked!"](/gorhill/uBlock/wiki/About-"This-other-extension-reports-more-stuff-blocked!")
  - [Memory footprint : what happens inside uBlock after installation](/gorhill/uBlock/wiki/Memory-footprint:-what-happens-inside-uBlock-after-installation)
  - [About the required permissions](/gorhill/uBlock/wiki/About-the-required-permissions)
  - [Filter lists : gorhill](/gorhill/uBlock/wiki/Filter-lists:-gorhill)
  - [[Filter lists : Snapy|Filter-lists-:-snapy]]
  - [What uBlock can and can not (currently) do](/gorhill/uBlock/wiki/What-%C2%B5Block-can-and-can-not-(currently)-do)
  - [What I expect uBlock to do in the (near) future](https://github.com/Snapy/uBlock/wiki/What-I-expect-uBlock-to-do-in-the-(near)-future)
  - [Tips and tricks waterfall](/gorhill/uBlock/wiki/Tips-and-tricks-waterfall)
    - [Tricks and tips](/gorhill/uBlock/wiki/Tricks-and-tips "empty") (see revisions)
- uBlock and others : 
  - [Blocking ads, trackers, malwares](/gorhill/uBlock/wiki/uBlock-and-others:-Blocking-ads,-trackers,-malwares)
  - [uBlock vs. ABP : efficiency compared](/gorhill/uBlock/wiki/uBlock-vs.-ABP:-efficiency-compared)
    - [Various videos showing side by side comparison of the load speed of complex sites](/gorhill/uBlock/wiki/Various-videos-showing-side-by-side-comparison-of-the-load-speed-of-complex-sites)
    - [Own memory usage : benchmarks over time](/gorhill/uBlock/wiki/Own-memory-usage:-benchmarks-over-time)
    - [Contributed memory usage : benchmarks over time](/gorhill/uBlock/wiki/Contributed-memory-usage:-benchmarks-over-time)
- Myths and counterpoints
  - [Myth : uBlock consumes over 80MB](/gorhill/uBlock/wiki/Myth:-uBlock-consumes-over-80MB)
  - [Myth : uBlock is just slightly less resource intensive than Adblock Plus](/gorhill/uBlock/wiki/Myth:-%C2%B5Block-is-just-slightly-less-resource-intensive-than-Adblock-Plus)
  - [Counterpoint : Who care about efficiency, I have 8 GB and/or a quad-core CPU](/gorhill/uBlock/wiki/Who-cares-about-efficiency,-I-have-8-GB-and%7Cor-a-quad-core-CPU)
  - [Counterpoints : unsorted](/gorhill/uBlock/wiki/Counterarguments)

###### Notes
<a name="1"/>1. Should be compatible with most Chromium-based browsers [[22+](/gorhill/uBlock/blob/master/platform/chromium/manifest.json#L52)].  
<a name="2"/>2. Should be compatible with most Firefox-based browsers [[24+](/gorhill/uBlock/blob/master/platform/firefox/install.rdf#L22)]. Compatible with Palemoon([25 & 26](/gorhill/uBlock/blob/master/platform/firefox/install.rdf#L49)).  Compatibility with themes may be incomplete with issues such as missing toolbar icon.  
<a name="3"/>3. Removed [Experimental features](/snapy/uBlock/wiki/Experimental-features)  
<a name="4"/>4.  
<a name="5"/>5. 