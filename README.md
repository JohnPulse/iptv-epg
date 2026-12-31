# IPTV EPG

Daily XMLTV programme guides for **Strong 8K** and **Trex**, with a focus on Portuguese channels. Both guides are free to download and contain programme information only.

## Available guides

| Provider | Coverage |
| --- | --- |
| [Strong 8K](#strong-8k) | 🇵🇹 Portugal, with partial coverage of 🇬🇧 UK, 🇺🇸 US and selected 4K and 8K channels |
| [Trex](#trex) | 🇵🇹 Portugal |

Coverage is limited to channels we can match to a programme guide. UK, US, 4K and 8K coverage is still a work in progress.

## Setup

Copy the URL for your provider, add it as an EPG or XMLTV source in your IPTV player and assign it to the corresponding playlist. Then refresh the guide.

### Strong 8K

```text
https://JohnPulse.github.io/iptv-epg/epg-strong8k.xml.gz
```

### Trex

```text
https://JohnPulse.github.io/iptv-epg/epg-trex.xml.gz
```

Both URLs serve gzip-compressed XMLTV files. Players that support this format can use the URLs directly.

**Channel logos** — If your player offers a logo preference, I recommend choosing logos from the EPG in your playlist settings.

## How it works

Both guides are generated and published automatically each day. It favours longer, more continuous coverage and can switch sources when a schedule becomes unavailable or outdated.

### Channel matching

- **Strong 8K** refreshes its channel list automatically. It uses channel identifiers, exact names and aliases, followed by conservative fuzzy matching. It also checks the country, channel number and quality labels to reduce incorrect matches.
- **Trex** uses a manually refreshed channel list. The guide includes alternative channel names to help players match streams that lack an EPG identifier. When several channels share an identifier, selected Portuguese channels take priority.

Some channels may remain unmatched. If a channel shows the wrong schedule, try assigning the correct guide manually in your player.

### XMLTV data

Each guide may include channel identifiers, names, logos, programme titles, descriptions, start and end times, and other metadata supplied by the upstream sources.

## Privacy and security

The published guides contain EPG metadata only. They are designed to exclude IPTV account credentials, private playlists and authenticated stream URLs.

You do not need an IPTV username or password to download either guide.

## FAQ

### Why did you create this project?

Matching channels by hand takes time, especially with a large playlist. I wanted to automate as much of that work as possible and share the results with others who use the same channel lineups.

### Why build another EPG when other services already exist?

I found several good options for US channels, but I struggled to find one that covered the Portuguese channels I use and matched the names and identifiers in my playlists.

### Can you add another provider?

Strong 8K and Trex are the only supported providers. I have no plans to add more at this time.

## Disclaimer

Channel coverage, schedules, logos and other metadata depend on upstream sources. Information may be incomplete, contain errors or change without notice.

## Support

If you find this project useful, you can support its development.

[![Donate via PayPal](https://img.shields.io/badge/PayPal-Donate-0070BA?logo=paypal&logoColor=white)](https://paypal.me/johnpulse)
