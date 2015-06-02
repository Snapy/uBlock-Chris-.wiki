[To be updated with dynamic URL filtering]

### The power of dynamic filtering

--

Since the very first version of the dynamic filtering feature, the developer has considered it as a key feature [add notes & links]. Users started wondering how to use it optimally and if it could be used as a replacement of other popular blockers but which require (much) more time learning to use (personal opinion) depending on the investment you want to put in...  
So this page lists how to use uBlock with dynamic filtering enabled from different approaches (NoScript, RequestPolicy, default-deny [personal notes], *ad blocker* [*not really related to DF*] and so on) using dynamic filtering. Ordered by ascending restrictiveness.

#### uBlock/Dynamic filtering as a mere reporting tool (aka _allow all_)

    * * * allow

Note that this forces all requests to be accepted/made by the browser.

> ##### uBlock/Dynamic filtering: turn off uBlock everywhere _except..._ (aka _blacklist mode_)

>      * * * allow
     [site to blacklist] * * noop   OR    * [site to blacklist] * noop  
1<sup>st</sup> rule is opposite of whitelist mode _whereas_ 2<sup>nd</sup> rule is to block globally a site (assuming it is blocked by another rule/filter).  



#### uBlock as an ad blocker (aka _whitelist mode_, **by default**)

 _**No** rules_ (i.e default setup + [[additionnal|Filter-lists-:-snapy]] [[lists|Lists-from-around-the-web]])  
\- - - - -  _and / or_  - - - - -  
`* [ad/tracking server to block] * block`  
It acts like a hosts file. Allowing you to go to the website depends on which uBlock you're using.  


#### uBlock as NoScript

    * * 3p-script block
    * * 3p-frame block

You might want considering to uncheck the "Hide placeholders" option to see the blank space left by blocked frames (use Policeman for an icon as in NoScript).


#### uBlock as RequestPolicy (aka [default-deny](/gorhill/uBlock/wiki/Dynamic-filtering:-default-deny) mode)

    * * 3p block
    * * 3p-frame block

You might want considering to uncheck the "Hide placeholders" option to see the blank space left by blocked frames/images or any other visual third-party resource.


#### uBlock as a strict blocker (aka block-**all**/allow-_exceptionally_)

    * * * block
    [site to unblock] * * noop

uBlock does not block the root document of a web page (as per ABP ... ; except uBlock Origin) so with this setup sites will first display only as text. Then by _nooping_ the domain/site you will see all resources you should need.


###### uBlock as Policeman

I will add tips for this setup (from time to time) but if you want that level of granularity you should install [Policeman](/futpib/policeman "Firefox only")<sup>[1](#1)</sup> or [uMatrix](/gorhill/umatrix "Chromium/Firefox based browsers"). Explanations below :  
uMatrix has a both per-scope & global referrer and user-agent spoofer and strict HTTPS, cache & cookies removing every `x` minutes and a few more privacy focused options along with some hosts files (from the Malware Domains [Ø spam404] and Multi-purpose [Ø Fanboy Merged List] sections).  
Policeman offers the opportunity to create/import rulesets which can be seen as combined dynamic filtering rules (such as the [useful rulesets](/gorhill/uBlock/wiki/Dynamic-filtering:-default-deny:-useful-rulesets)) but with some of uMatrix syntax (like https). It is really powerful once you know how to write them (I am actually working on a ruleset to allow YouTube(c) videos everywhere without being tracked by Google/logged in) because it allows to write rules that wouldn't work in the actual state of dynamic filtering such as `* imgur.com image allow` (inspired by [this issue](/chrissaljoudi/uBlock/issues/840), _read for interesting details_) but that can be performed combined with the classic filter syntax.  

--

**Important note :** Prefer `noop` over `allow` to un-break a website whenever possible as `allow` **forces** requests to be performed.

--
##### Notes  
<a name="1"/>1. Development seems on hold (no major commits in a few months).  