_This article explains part of Radio 2.0 in plain words. It is not normative: where it differs from the [specification](https://radio2.org/specification/), the specification is right._

**Radio 2.0 is an open standard for live internet radio in which a station publishes one JSON file, the manifest, that says who it is and how to hear it.** Players and directories read that file to find the station, show what is playing and keep following the station when its streams move. The standard is a working draft, version 0.2.4-draft, and is released under the MIT licence.

| | |
| --- | --- |
| **Full name** | Radio 2.0 station manifest |
| **Version** | 0.2.4-draft (manifests declare `"specVersion": "0.2"`) |
| **Status** | Working draft, open for comment, not stable |
| **Licence** | MIT |
| **Home** | [radio2.org](https://radio2.org) |
| **Maintainer** | TEND STACK LLC and contributors |
| **Specification** | [radio2.org/specification](https://radio2.org/specification/) |

## Why it exists

Internet radio links break. A station changes host, port or audio format, and every directory and app that saved the old stream URL now points at nothing. Logos get copied from directory to directory and degrade on the way. Nobody holds the station's own record, so every directory keeps its own copy. The story is told on [[History]].

Radio 2.0 moves the record back to the station. The station publishes it on its own domain, and everyone else reads it from there.

## What a station publishes

The manifest describes the station: its name, language, branding, a list of audio streams, and optionally its over-the-air transmissions, live event addresses, schedule, contact details and ways for listeners to support it. See [[Manifest]].

## Design principles

- **One format.** JSON only, with published JSON Schemas, so the data model is machine-checkable.
- **The station is the source.** A manifest counts only when the station's own homepage origin serves or links it. See [[Verification and ownership]].
- **Identity is not a URL.** The station is followed by a permanent [[GUID]], so stream hosts can change without losing listeners.
- **Nothing is replaced.** ICY metadata and Icecast or SHOUTcast streams keep working. See [[ICY metadata and existing streams]].
- **Reuse existing standards.** HTTP, Server-Sent Events, RFC 3339 times, and the Podcasting 2.0 value block. See [[Relationship to Podcasting 2.0]].
- **Keep it small.** CONTRIBUTING says a rule that no publisher or consumer will implement does not belong in the standard.
- **Privacy by default.** Contact fields are opt-in, listener counts appear only where already public, and events never announce upcoming songs.

## How the pieces fit together

```
 Station                                   Player or directory
 -------                                   -------------------
 homepage ---- HTML link ----------+
 /.well-known/radio-manifest.json -+--->  Discovery  (find the manifest)
 stream ---- Link header ----------+            |
                                                v
 manifest (JSON) <-------------------   Verification (does the homepage origin vouch?)
   |-- streams                                  |
   |-- events (SSE + poll) ---------->   Live events (now playing, shows)
   |-- schedule ---------------------->  Schedule
   |-- contact, value --------------->   Contact, Value for value
```

A consumer finds the manifest with [[Discovery]], checks it with the rules in [[Verification and ownership]], follows the station by [[GUID]], and reads [[Live events]] for what is playing.

## What it is not

- It is not a replacement for Icecast, SHOUTcast or ICY metadata.
- It is not a directory. A directory is one kind of consumer.
- It is not a payment service. Payments go wallet to wallet; see [[Value for value]].
- It is not a video delivery standard yet. See [[Visual radio]].
- It is not stable. While the version starts with `0.`, any release may change anything. See [[Versioning and releases]].

## Who uses it

The specification defines a **publisher** (serves manifests and events), a **consumer** (reads them: a player, an app or a directory) and a **directory** (a consumer that lists many stations). Guides for each group are on the website: [publishers](https://radio2.org/publishers/) and [players](https://radio2.org/players/).

## See also

- [[Manifest]]
- [[Discovery]]
- [[Live events]]
- [[History]]
- [[Glossary]]
- [[Open questions]]

## References

- [Specification, section 1 Overview](https://radio2.org/specification/#1-overview)
- [README](https://github.com/Tend-Stack/radio2/blob/main/README.md)
- [Blog: Born out of necessity](https://radio2.org/blog/born-out-of-necessity/)
- [CONTRIBUTING, ground rules](https://github.com/Tend-Stack/radio2/blob/main/CONTRIBUTING.md)
