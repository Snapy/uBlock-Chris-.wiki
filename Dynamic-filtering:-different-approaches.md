\## [Header which recaps page goal]

Since the very first version of the dynamic filtering feature, the developer has considered it as a key feature [add notes & links]. Users started wondering how to use it optimally and if it could be used as a replacement of other popular blockers but which require much more time learning to use (personal opinion)   
So this page lists how to use µBlock with dynamic filtering enabled from different approaches (NoScript, RequestPolicy, default-deny [personal notes], *ad blocker* [*not really related to DF*] and so on) using dynamic filtering. Ordered by ascending restrictiveness.

#### µBlock/Dynamic filtering as a mere reporting tool (aka allow all)

    * * * allow


> ##### µBlock/Dynamic filtering: turn off µBlock everywhere except (aka allow-all/block-exceptionally)
>
>     * * * allow
>     [site to block] * * noop

Note that this forces all requests to be accepted by the browser.


#### µBlock as an ad blocker (aka whitelist mode, _default mode_)

 _**No** rules_ (i.e default setup + [[additionnal|Filter-lists-:-snapy]] [[lists|Lists-from-around-the-web]]) or  
`[ad/tracking site/server to block] * * block`

It acts like hosts file but allows you to go to the web site if you want (not sure).


#### µBlock as NoScript

    * * 3p-script block
    * * 3p-frame block

You might want considering to uncheck the "Hide placeholders" option to see the blank space left by blocked frames (use Policeman for an icon as in NoScript).


#### µBlock as RequestPolicy (aka [default-deny](/gorhill/uBlock/wiki/Dynamic-filtering:-default-deny) mode)

    * * 3p block
    * * 3p-frame block

You might want considering to uncheck the "Hide placeholders" option to see the blank space left by blocked frames/images or any other visual third-party resource.


#### µBlock as blacklist mode (aka block-all/allow-exceptionally)

    * * * block
    [site to unblock] * * noop

µBlock does not block the root document of a web page (as per ABP ...) so with this setup site will first display only as text. Then by nooping the domain/site you will see all resources you should need.


###### µBlock as Policeman

I will try to add tips for this setup but if you want that level of granularity you should install [Policeman](/futpib/policeman "Firefox") or [µMatrix](/gorhill/umatrix "Chromium").



**Important note :** Prefer `noop` over `allow` to un-break a website whenever possible as `allow` **forces** requests to be performed 