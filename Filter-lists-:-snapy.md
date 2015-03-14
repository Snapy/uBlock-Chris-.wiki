If you use [default-deny](/gorhill/uBlock/wiki/Dynamic-filtering:-default-deny) (you should) or any other 3rd party request blocking approach/extension, you _don't_ need to enable filter lists. There are (too many) nasties left unblocked by mainstream static filters.  
I also have the feeling that default-deny _might_ be better than Fanboy's lists to block (3rd party) social content. I now find Fanboy's lists to be too aggressive, some users reported that some cosmetic filters in the "Social Blocking List" also block Facebook logo even when it is just to illustrate a blog or news article.

***
I actually have 3 different configurations, each of them being a combination of 3 setups : one to block known harmful domains (always used), another one for ads and a last one for social/privacy stuff. Here is my selection of lists :  
##### Common
  - Personal
- *My filters<sup>[0](#0)</sup>*
- µBlock filters
- µBlock filters - Privacy
  - Ads
- **¤** Anti-Adblock Killers<sup>[1](#1)</sup>
- EasyList
- Peter Lowe's Ad server List
  - Privacy<sup>[5 !](#5 "Important note")</sup>
- **¤** EasyPrivacy
- **¤** Fanboy's Enhanced Tracking List
  - Social
- Anti-Facebook List : to get rid of Facebook.
- **¤** Fanboy's Social Blocking List : **only** if you don't use/want social integration (not always used).

##### Hosts (_do not select_ if using along µMatrix)
  - Malware<sup>[2](#2)</sup>
- Malware Domain List
- Malware domains
- Spam404<sup>[3](#3)</sup>
  - Multipurpose
- Dan Pollock’s hosts file‎
- hpHosts’s Ad and tracking servers‎ ([important note](/gorhill/uBlock/wiki/Block-more,-way-more "Block more, way more"))
- MVPS HOSTS

##### Regions, Languages
- EU: Prebake - Filter Obtrusive Cookie Notices
- _My language list_

##### Others<sup>[4](#4 "And many more...")</sup>
- Adblock Warning Removal List
- AntiPubWeb (FR)
- [my-ublock-static-filters]‎

=> ~ 105 000 network filters and ~ 41 500 cosmetic filters (14 Mar. 2015)

As opposed to default lists :  
=> ~ 62 500 network filters and ~ 33 100 cosmetic filters (14 Mar. 2015)


*Quite important :* Use at your own risks, although there shouldn't be any. I haven't had any breakage and my browser doesn't feel slow.

###### Notes

<a name="0"/>0. Only a few filters : cosmetic, to hide casual annoyances and exceptions to unbreak sites. Made my own self maintained list hosted on GitHub.  
<a name="1"/>1. Don't forget to install the [userscript](/reek/anti-adblock-killer/blob/master/README.md#anti-adblock-killer--reek "Homepage on GitHub") ([direct link](https://raw.githubusercontent.com/reek/anti-adblock-killer/master/anti-adblock-killer.user.js))  
<a name="2"/>2. Regarding Malware domains (long-lived)‎ see [this issue] (/gorhill/ublock/issues/758 "Malware domains long-lived no longer necessary?").  
<a name="3"/>3. Keep Spam404 selected even if you use µMatrix (not included by default).  
<a name="4"/>4. Other lists you might consider using are listed [here](/gorhill/uBlock/wiki/Filter-lists-from-around-the-web) (main ublock wiki) and [[here|Lists-from-around-the-web]] (my wiki).  
<a name="5"/>5. Keep in mind that this will block self-hosted analytics tools (e.g Piwik) that don't rely on centralized servers (as opposed to Google Analytics) and that *can* be used by webmasters to improve the user experience of their website and *not* for tracking purposes. So use wisely.

**¤** : Optional but no breakage

Maybe should test some Adguard filters.