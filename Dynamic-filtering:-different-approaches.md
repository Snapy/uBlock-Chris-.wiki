### The power of dynamic filtering

--

Since the very first version of the dynamic filtering feature, the developer has considered it as a key feature [add notes & links]. Users started wondering how to use it optimally and if it could be used as a replacement of other popular blockers but which require (much) more time learning to use (personal opinion) depending on the investment you want to put in...  
So this page lists how to use µBlock with dynamic filtering enabled from different approaches (NoScript, RequestPolicy, default-deny [personal notes], *ad blocker* [*not really related to DF*] and so on) using dynamic filtering. Ordered by ascending restrictiveness.

#### µBlock/Dynamic filtering as a mere reporting tool (aka _allow all_)

    * * * allow

Note that this forces all requests to be accepted by the browser.

> ##### µBlock/Dynamic filtering: turn off µBlock everywhere _except..._ (aka _blacklist mode_)
>
>     * * * allow
>     [site to blacklist] * * noop



#### µBlock as an ad blocker (aka _whitelist mode_, **by default**)

 _**No** rules_ (i.e default setup + [[additionnal|Filter-lists-:-snapy]] [[lists|Lists-from-around-the-web]]) or  
`[ad/tracking server to block] * * block`

It acts like hosts file but allows you to go to the web site if you want (not sure).


#### µBlock as NoScript

    * * 3p-script block
    * * 3p-frame block

You might want considering to uncheck the "Hide placeholders" option to see the blank space left by blocked frames (use Policeman for an icon as in NoScript).


#### µBlock as RequestPolicy (aka [default-deny](/gorhill/uBlock/wiki/Dynamic-filtering:-default-deny) mode)

    * * 3p block
    * * 3p-frame block

You might want considering to uncheck the "Hide placeholders" option to see the blank space left by blocked frames/images or any other visual third-party resource.


#### µBlock as a strict blocker (aka block-**all**/allow-_exceptionally_)

    * * * block
    [site to unblock] * * noop

µBlock does not block the root document of a web page (as per ABP ...) so with this setup sites will first display only as text. Then by _nooping_ the domain/site you will see all resources you should need.


###### µBlock as Policeman

I will add tips for this setup (from time to time) but if you want that level of granularity you should install [Policeman](/futpib/policeman "Firefox") or [µMatrix](/gorhill/umatrix "Chromium"). Explanations below :  
µMatrix has a both per-scope & global referrer spoofer and strict HTTPS, cache & cookies removing every `x` minutes and a few more privacy focused options along with some hosts files (from the Malware Domains [Ø spam404] and Multi-purpose [Ø Fanboy Merged List] sections).  
Policeman offers the opportunity to create/import rulesets which can be seen as combined dynamic filtering rules (such as the [useful rulesets](/gorhill/uBlock/wiki/Dynamic-filtering:-default-deny:-useful-rulesets)) but with some of µMatrix syntax (like https). It is really powerful once you know how to write them (I am actually working on a ruleset to allow YouTube(c) videos everywhere without being tracked by Google) because it allows to write rules that wouldn't work in the actual state of dynamic filtering such as `* imgur.com image allow` (inspired by [this issue](/gorhill/uBlock/issues/840), _read for interesting details_) but that can be performed combined with the classic filter syntax.  

--
**Important note :** Prefer `noop` over `allow` to un-break a website whenever possible as `allow` **forces** requests to be performed 