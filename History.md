_This article explains part of Radio 2.0 in plain words. It is not normative: where it differs from the [specification](https://radio2.org/specification/), the specification is right._

**The history of Radio 2.0 is the story of a working station-data format that began inside a web player, became an open draft standard, and was reset to version 0.2 so that its number would not promise more stability than it had.** The sources record the origin, the reasons for the reset and the later draft revisions.

| | |
| --- | --- |
| **Origin** | Written for OndaCast, a web player for live radio, podcasts and audiobooks |
| **Origin story** | Blog post "Born out of necessity" by Wilkin Santana, dated 2026-11-29 |
| **Earlier draft** | 1.1.0 (superseded) |
| **Current draft** | 0.2.4-draft |
| **Repository move** | Website source moved into the specification repository on 2026-11-29 |

## The problem

According to the origin post, the author built OndaCast, a player carrying tens of thousands of stations, and saw the same failures repeatedly. A station moves hosts, changes a port or switches from MP3 to AAC, and the saved stream link dies without anyone telling the directories. Logos are copied from directory to directory and arrive on a phone as a blurry or wrong image. Station owners cannot control how they appear, directories fix records by hand, and app developers ship broken links and take the blame. The post sums it up: everybody had a copy of the station, nobody had the station itself.

## The idea

OndaCast needed one place where a station says who it is and how to hear it, owned by the station. That became the manifest: a small JSON file on the station's own domain, with a permanent identity, a list of streams, original branding, and three ways to be found. The post then explains why the work was opened: a fix that works only inside one app does not fix radio. The specification, schemas, examples and the Go reference tools were published under the MIT licence.

## The 1.1.0 draft

An earlier draft carried version 1.1.0 and allowed XML, YAML and TOML as well as JSON. The changes document records that nothing had been implemented against it.

## Version 0.2.0-draft

The number was reset to 0.2.0-draft because a 1.x number promised stability that did not exist. Main changes:

- JSON only; XML, YAML and TOML dropped.
- JSON Schemas added.
- Discovery added (well-known address, HTML link, HTTP `Link` header).
- `manifestUrl`, verification and `locked` added.
- `events` with `sse` and `poll` replaced the earlier live-events member; WebSocket dropped.
- Typed events with ids and resume.
- The `value` block aligned with Podcasting 2.0.
- Security tiers and caching kept, with extra rules for servers fetching on others' behalf.
- Claims that ICY "breaks decoders" removed.

## Later drafts

| Draft | Main change |
| --- | --- |
| 0.2.1 | "Radio 2.0" confirmed as the name; streams of one programme; normalisation section; discovery fallback; URL equality defined |
| 0.2.2 | The `broadcast` object and transmissions (FM, AM, HD Radio, DAB+ and more); per-stream `carries`; regulator identifiers |
| 0.2.3 | Postal address in `contact`; social platform tokens |
| 0.2.4 | `XK` accepted as a country code; rules on taken guids; real ISO country codes required |

Draft revisions of 0.2 change no wire format, so manifests still declare `"specVersion": "0.2"`.

## One repository

On 2026-11-29 the website source moved from a separate repository, now archived, into the `site/` folder of the specification repository. The site is rebuilt on every push to the main branch, so a change to the specification reaches radio2.org right away.

## See also

- [[Radio 2.0]]
- [[Versioning and releases]]
- [[Governance]]
- [[ICY metadata and existing streams]]
- [[Relationship to Podcasting 2.0]]

## References

- [Blog: Born out of necessity](https://radio2.org/blog/born-out-of-necessity/)
- [Blog: The specification and this site now share one repository](https://radio2.org/blog/one-repository/)
- [Changes from the 1.1.0 draft](https://radio2.org/changes/) and [CHANGES-FROM-DRAFT.md](https://github.com/Tend-Stack/radio2/blob/main/CHANGES-FROM-DRAFT.md)
- [Specification header](https://radio2.org/specification/#radio-20-station-manifest)
