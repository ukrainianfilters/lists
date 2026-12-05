<p align="right">
  <b>English</b> | <a href="README.md">Українська</a>
</p>

![Project Banner](./assets/banners/banner_github.png)

# Ukrainian Ad & Privacy Filters

Ukrainian Ad & Privacy Filters are web filters that remove unwanted content from Ukrainian websites, including ads, annoying elements, trackers, and malicious scripts.

Filtering rules are created individually for each web resource belonging to the Ukrainian segment of the internet. Quality is more important to us than quantity, so we ensure that our filters work as efficiently as possible on popular sites, especially news outlets.

#### Regarding AdGuard Ukrainian and RU AdList Lists

These filter lists, managed by Russians, were for a long time the only available solutions for Ukrainian users. We decided to create an alternative to these lists, and here is why:

* **Low quality of filtering rules**: neither AdGuard Ukrainian nor RU AdList [remove](https://mastodon.online/@myroslavandriychuk/112880684064496638) ad blocks 100%, even on leading Ukrainian [news resources](https://mastodon.online/@yaryna/112892310921396229).
* **Politically motivated filtering rules**: RU AdList contains rules that [purposefully block banners](https://github.com/uBlockOrigin/uBlock-issues/issues/2692#issuecomment-2849079284) of Ukrainian charitable foundations helping the Security and Defense Forces of Ukraine.
* **Redundancy**: these two lists simultaneously contain filtering rules for Russia (as the main country), Ukraine, Belarus, Kazakhstan, Uzbekistan, Azerbaijan, and other post-Soviet countries, which in turn affects performance, as the user downloads thousands of filtering rules for foreign websites they will likely never visit.

## Combined Filter Lists

**Ukrainian Ad & Privacy Filters** — a combined filter list (Ads + Privacy + Annoyances) designed to remove ads and annoying elements from Ukrainian websites, block trackers, malicious scripts, and dangerous web resources:
```
https://cdn.jsdelivr.net/gh/ukrainianfilters/lists@main/combined/combined.txt
```

## Standalone Filter Lists

The filter lists below are already included in the combined `Ukrainian Ad & Privacy Filters` list. However, if for some reason you want to use only individual lists, you can install them separately.

**Ukrainian Ad Filter** — removes ads from Ukrainian websites:
```
https://cdn.jsdelivr.net/gh/ukrainianfilters/lists@main/ads/ads.txt
```

**Ukrainian Privacy Filter** — blocks trackers and malicious scripts, reducing the ability of third parties to track your online behavior:
```
https://cdn.jsdelivr.net/gh/ukrainianfilters/lists@main/privacy/privacy.txt
```

**Ukrainian Annoyance Filter** — blocks annoying elements (cookie notices, pop-ups, banners, etc.):
```
https://cdn.jsdelivr.net/gh/ukrainianfilters/lists@main/annoyances/annoyances.txt
```

## Extended Filter Lists

**Ukrainian Ad & Privacy Filters: Comments** — removes comments from Ukrainian websites along with trackers embedded in popular commenting systems like disqus.com, ensuring privacy, reducing the risk of phishing links, and protecting against toxic content (trolling, disinformation, etc.):
```
https://cdn.jsdelivr.net/gh/ukrainianfilters/lists@main/extended/comments.txt
```

## Adapted Rule Formats

If you use network-level or operating system-level blocking, use these links.

#### Pi-hole

```
https://cdn.jsdelivr.net/gh/ukrainianfilters/lists@main/pi-hole/pi-hole.txt
```

#### Hosts

```
https://cdn.jsdelivr.net/gh/ukrainianfilters/lists@main/hosts/hosts.txt
```

> [!IMPORTANT]
> DNS blockers work only with [domain names](https://github.com/ukrainianfilters/lists/issues/297), not with webpage code. Because of this, the lists do not contain cosmetic filters, third-party blocking rules, or filtering rules based on specific HTTP request patterns.

## Browser and Extension Compatibility

#### Browsers with built-in ad blocking:

* [Brave](https://brave.com/)
* [Brave Origin](https://brave.com/origin/)
* [Opera](https://www.opera.com/)
* [Vivaldi](https://vivaldi.com/)

#### Browser extensions:

* [Adblock Plus](https://adblockplus.org/)
* [Ghostery](https://www.ghostery.com/ghostery-ad-blocker)
* [uBlock Origin](https://ublockorigin.com/)

Detailed installation instructions are available at [this link](https://github.com/ukrainianfilters/lists/wiki).

> [!TIP]
> Due to [Manifest V3](https://www.eff.org/deeplinks/2021/12/googles-manifest-v3-still-hurts-privacy-security-innovation) limitations, ad-blocking extensions have lost a significant portion of their capabilities. For the best filtering experience, we recommend using browsers with built-in modules like Brave / Brave Origin. Built-in blocking operates at the browser level and is not subject to extension limitations.

> [!NOTE]
> If your browser or extension supports automatic updates for imported lists, the filter lists will be updated automatically every 2 days.

## Feedback

If you find websites missing filtering rules (you see ads, annoying elements, trackers) or where our filtering rules do not work properly, please [let us know](https://github.com/ukrainianfilters/lists/issues/new/choose).

## Contributing

If you have created filtering rules and want them added to the respective filter lists, please review the [list contribution standards](https://github.com/ukrainianfilters/lists/blob/main/CONTRIBUTING.md) and the project's sandbox workflow.

## License

Ukrainian Ad & Privacy Filters are distributed under the terms of the [GNU General Public License v3.0](https://github.com/ukrainianfilters/lists/blob/main/LICENSE)