If you use ["enhanced"](/gorhill/uBlock/wiki/Dynamic-filtering:-Benefits-of-blocking-3rd-party-iframe-tags) [Easy mode](/gorhill/uBlock/wiki/Blocking-mode:-easy-mode) or [medium mode](/gorhill/uBlock/wiki/Blocking-mode:-medium-mode) (you should) or any other 3rd party request blocking approach/extension, you _don't_ need to enable filter lists. As gorhill points out, there are still many nasties left unblocked by mainstream static filters.  
I also have the feeling that **dynamically** blocking 3rd party requests _is_ better than using Fanboy's lists (Social/Annoyance) to block (3rd party) social content. I think they are too aggressive as some users reported : the "Social Blocking List" also blocks/hides Facebook logo even when not used for sharing/social purposes (e.g [this issue](/gorhill/uBlock/issues/809 "Images for social media like Twitter, Facebook, etc, don't display")) .

***

I actually have different configurations, each one of them being a combination of the 4 : 
 1. one to block known harmful domains & malware (always used)  
 3. one for tracking domains/privacy protection (always used)  
 2. one for ads  
 4. one for social stuff (_never_ used)  

Here is my selection of lists : 
##### Common
  - Personal
- *My filters<sup>[0](#0)</sup>*
- uBlock filters - Badware risks
- uBlock filters - Privacy
- uBlock filters - Unbreak
  - Ads
- Adblock Warning Removal List
- Anti-Adblock Killers<sup>[1](#1)</sup>
- EasyList
- Peter Lowe's Ad server List
  - Privacy
- Basic tracking list by Disconnect‎
- :warning: **¤** EasyPrivacy<sup>[**5 !** ](#5 "Important note")</sup>
- Fanboy's Enhanced Tracking List
  - Malware Domains
- Malvertising filter list by Disconnect‎
- Malware filter list by Disconnect‎
- Spam404
  - Social
- Anti-Facebook List : to get rid of Facebook.
- :warning: Fanboy's Social Blocking List : **only** if you don't use/want social integration.

##### Hosts (_do not select_ if using along uMatrix)
  - Malware<sup>[2](#2)</sup>
- Malware Domain List
- Malware domains
- <sub>Spam404</sub><sup>[3](#3)</sup>
  - Multipurpose
- Dan Pollock’s hosts file‎
- hpHosts’s Ad and tracking servers‎<sup>[**Important** note](/gorhill/uBlock/wiki/Block-more,-way-more "Block more, way more")</sup>
- MVPS HOSTS

##### Regions, Languages
- EU: Prebake - Filter Obtrusive Cookie Notices
- _Your language list_

##### Others<sup>[4](#4 "And many more...")</sup>
- AntiPubWeb (FR)
- Spyware filter (Adguard)
- [my-ublock-static-filters]‎<sup>[note 6](#6 "From pastebin")</sup>
- Block-EU-Cookie-Shit-List‎
- Snapy static filters

=> 120 000+ network filters and 44 000+ cosmetic filters (08 Sep 2015)<sup>[note 7](#7 "Small note")</sup>

As opposed to default lists :  
 => ~ 50 300 network filters and ~ 34 300 cosmetic filters (11 Oct 2015)



###### Notes

<a name="0"/>0. Types of filters : cosmetic, to hide casual annoyances ; exceptions to unbreak sites ; normal filters to filter behind-the-scenes requests. Made my own maintained list hosted on GitHub.  
<a name="1"/>1. Don't forget to install the [userscript](/reek/anti-adblock-killer/blob/master/README.md#anti-adblock-killer--reek "Homepage on GitHub") <sup>[[direct link] (https://raw.githubusercontent.com/reek/anti-adblock-killer/master/anti-adblock-killer.user.js)]</sup> (_optional_).  
<a name="2"/>2. Regarding Malware domains (long-lived)‎ see [this issue] (/chrisaljoudi/ublock/issues/758 "Malware domains long-lived no longer necessary?"). As of march 2015 this list is included in Malware domains (the count is 0 if both are enabled) as said by the list's maintainers.  
<a name="3"/>3. Keep Spam404 selected even if you use uMatrix (not included by default).  
<a name="4"/>4. Other lists you might consider using are listed [here] (/gorhill/uBlock/wiki/Filter-lists-from-around-the-web) (main uBlock wiki) (and [[here|Lists-from-around-the-web]] (my wiki)).  
<a name="5"/>5. Keep in mind that this will block self-hosted analytics tools (e.g Piwik) that don't rely on centralized servers (as opposed to Google Analytics) and that _can_ be used by webmasters to improve the user experience of their website and *not* for tracking purposes (e.g user behavior). So use wisely.  
<a name="6"/>6. The [pastebin](http://pastebin.com/raw.php?i=sEFfdDys).  
<a name="7"/>7. Some of the lists are not used (tedious job to have them all).  

**¤** : Optional but no breakage