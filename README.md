# uSloplist
Anti- AI/SEO filter list and ruleset for [uBlacklist](https://github.com/iorate/ublacklist) and [uBlock Origin](https://github.com/gorhill/uBlock).

## Purpose
Since the rise of digital advertising, the World Wide Web begins being filled with low-quality, mass-produced content farms. Some articles are written for search engines rather than people. The content farms' goals are not to provide straightforward answers, but to data-mine the viewers, waste their time and show them as many ads as possible, some even leading to malware. 

The goal of the uSloplist project is to provide a politically-neutral blacklist to filter out the AI-generated media and search engine optimized websites, and highlight straightforward, privacy-friendly and AI-free websites, which are usually buried under algorithms.

### Examples of content farms
- Affiliate link spam - biased media that contains a lot of referral links
- Elsagate - inappropriate media that is made for children
- Fake memoir - misleading media with disinformation about its author(s)
- SEO/Spamdexing - bloated media with unnecessary words in order to satisfy to algorithms


## Features

- Blacklist
  - Blocks more than 2K websites and images
  - Wildcards detect new AI websites automatically
  - Itch.io blacklist with 6.1K+ AI "users" and all of their slopware
  - Steam blacklist with 2K+ AI slop apps, listed by curators[^1][^2]
  - YouTube/Invidious blacklist with thousands of videos
- Whitelist
  - Prevents itself from blocking important websites
  - Priority list
    - Highlights AI-free websites (uBlacklist only)
- Free speech
  - Users are encouraged to share feedback on GitHub

## Setup
### uBlacklist
> [!TIP]
> This ruleset is meant to be used along with [Huge AI Blocklist](https://github.com/laylavish/uBlockOrigin-HUGE-AI-Blocklist) for optimal results.

1. Open addon options
2. Scroll down to "Subscription", and then click "Add a subscription".
3. Paste in...

uSloplist for uBlacklist (default)
  
```
https://raw.githubusercontent.com/Wakelock/uSloplist/refs/heads/main/uBlacklist.txt
```

<details>
<summary>uSloplist Nuclear for uBlacklist (optional extension) </summary>

<br>
  
```
https://raw.githubusercontent.com/Wakelock/uSloplist/refs/heads/main/uBlacklist_nuclear.txt
```

</details>

### uBlock Origin
1. Open addon options
2. Click "Filter lists", and then select "Import..."
3. Paste in...

uSloplist for uBlock Origin (default)

```
https://raw.githubusercontent.com/Wakelock/uSloplist/refs/heads/main/uBlock.txt
```


## Q&A

#### 1. Which websites does it block?
> Sites which:
> - Host a lot of AI slop, especially from companies who invest in AI (e.g., Adobe).
> - - Credible or popular websites are whitelisted, but specific parts of them could be filtered if they contain too much slop and little to no educational value.
> - Stream stolen music altered by AI beyond comprehension, especially without being classified as such.
> - Publish [likely-AI](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) articles that were written by a fake writer. Politics are excluded, unless the article is confirmed to be AI-generated ([Slopaganda](https://en.wikipedia.org/wiki/Slopaganda)); lacks any external citations whatsoever, or contains affiliate link spam.
> - Make tutorials on AI and [SEO](https://en.wikipedia.org/wiki/Search_engine_optimization) (which encourage [spam](https://en.wikipedia.org/wiki/Spamdexing) to be prioritized over straight-to-the-point articles).
> - Overpraise and shill AI without ever criticizing it, and encourage over-relying on it.

#### 2. Does uSloplist block political content?
> *Mostly not*. Political sites are less likely to be blocked, in order to prevent censorship and bias. The only such websites intended to be blocked must be obscure, baseless and almost if not completely AI-generated, whose images show up on search results. Hoewever, temporarily disabling filters when searching for sensitive topics is recommended.
#### 3. Which are most likely false positives?
> We try our best to avoid false positives. The most likely false positives would be from photos, which overuse: Focus blur; Oilify; Sharpen, or other filters, and art, which we deem: "soulless"; "disproportionate", or "excessively smooth and colorful" (e.g., [Corporate Memphis](https://en.wikipedia.org/wiki/Corporate_Memphis)), or from music, which we deem "unnatural" due to "overuse of audio trimming and [AutoTune](https://en.wikipedia.org/wiki/Autotune)".
#### 4. Which characteristics of a website could contribute to blocking?
> Although the characteristics are not enough when standalone, they could help us decide whether to block a website or not. Included are characteristics such as:
> - required account creation and JavaScript;
> - pestering users to disable AdBlockers;
> - unknown authorship;
> - DRM and "copy protection";
> - blocking VPNs/Tor/proxies; etc.
>
> If we're still unsure whether to block a website or not, we could just partially blacklist it (e.g., from non-web categories).
#### 5. How to whitelist a blocked site?
> 1. Visit a search results page, click the uBlacklist logo at the top right corner.
> 2. Mouseover at the blocked website (which should be highlighted), and then click the uBlacklist logo which just appeared.
> 3. A menu should pop up, then click "Unblock".
> 
> If you imported uSloplist (which is not recommended), that would remove the site from your list. If you subscribed to uSloplist, that would add the site with an additional "@" at its line's beginning to your own list.
> If you believe that the said site has been unjustly blacklisted, feel free to read CONTRIBUTING.md first and then [report an issue](https://github.com/Wakelock/uSloplist/issues/new). However, wasting our time on obviously AI-generated websites would result in a permanent block.

## See also
- [AI uBlock Origin Blacklist](https://github.com/alvi-se/ai-ublock-blacklist) - AI blacklist (i.e., similar to uSloplist)
- [AI warning for Steam](https://github.com/seeeeew/aiwarningforsteam) - warning for AI software from Steam
- [AIMania](https://github.com/Vxrpenter/AIMania)
- [DuckDuckGo No AI](https://noai.duckduckgo.com/)
- [HarmonyDagger](https://github.com/jaschadub/harmonydagger)
- [Miasma](https://github.com/austin-weeks/miasma)
- [Universal Android Debloater Next Generation](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/) - delete slopware from Android devices
[^1]: https://store.steampowered.com/curator/45255963/
[^2]: https://store.steampowered.com/curator/45505925-AI-Check-2/
