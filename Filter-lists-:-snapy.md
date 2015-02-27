You should use [default-deny](/gorhill/uBlock/wiki/Dynamic-filtering:-default-deny) now or any other 3rd party request blocking approach. There are more or less nasties left unblocked by mainstream static filters (too many according to gorhill).

***
   Here is my selection of lists :  
##### Common  
  - Personal
- *My filters* (only a few filters, mostly cosmetic, to hide annoyances)
- µBlock filters
- µBlock filters - Privacy
  - Ads
- Anti-Adblock Killers (with the userscript)
- EasyList
- Peter Lowe's Ad server List<sup>[1](#1)</sup>
  - Privacy
- EasyPrivacy
- Fanboy's Enhanced Tracking List
  - Social
- Anti-Facebook List : to get rid of Facebook.
- Fanboy's Social Blocking List : **only** if you don't use/want social networks/sharing (not always used).

##### Hosts (***do not select*** if using along µMatrix)
  - Malware<sup>[2](#2)</sup>
- Malware Domain List
- Malware domains
- Spam404<sup>[3](#3)</sup>
  - Multipurpose
- Dan Pollock’s hosts file‎
- hpHosts’s Ad and tracking servers‎ ([[important note|Block-more,-way-more]]("Block more, way more"))
- MVPS HOSTS

##### Regions, Languages
- EU: Prebake - Filter Obtrusive Cookie Notices
- *My language list* (FR)
- AntiPubWeb (FR)

=> ~ 113 000 network filters and ~ 41 000 cosmetic filters (26 Feb. 2015)

As opposed to default lists :

=> ~ 60 000 network filters and ~ 33 000 cosmetic filters (26 Feb. 2015)

And many more<sup>[4](#4)</sup>...

###### Notes

[<a name="1"/>1] Only ~ 1 000 used out of ~ 2 500 in my configuration (<sub>![Number of filter used](https://raw.githubusercontent.com/Snapy/uBlock/master/doc/img/Peter-filter-count.png)</sub>) so I don't always use it (although I should) but 99% is used with default preselected filter lists.

[<a name="2"/>2] Regarding Malware domains (long-lived)‎ see [this issue] (/gorhill/ublock/issues/758 "#758").

[<a name="3"/>3] Keep Spam404 selected even if you use µMatrix (not included by default).

[<a name="4"/>4] Other lists you might consider using are listed [here](/gorhill/uBlock/wiki/Filter-lists-from-around-the-web) (main ublock wiki) and [here](/snapy/uBlock/wiki/Lists-from-around-the-web) (my wiki).

*Quite important :* Use at your own risks, although there shouldn't be any. I haven't had any breakage and my browser doesn't feel slow.
