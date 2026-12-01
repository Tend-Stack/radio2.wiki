Welcome to the Radio 2.0 wiki.

**Radio 2.0 is a small open standard for live internet radio that fixes a big problem.** Every radio app and directory keeps its own copy of every station, and plenty of those copies are wrong; when a station moves its stream, its listings break one at a time. With Radio 2.0 a station publishes one JSON file, the manifest, and players and directories use it to find the station, show what is playing and keep following it when its streams move.

This wiki explains the standard in plain words, one article per topic, and also keeps the lists that change often: implementations, stations and project notes.

The wiki is a guide, not the standard. The normative text is the [specification](https://radio2.org/specification/) on radio2.org, and where an article differs from it, the specification is right.

## Radio 2.0 at a glance

| | |
| --- | --- |
| **Current version** | 0.2.4-draft (working draft, not stable) |
| **Licence** | MIT |
| **Maintainer** | TEND STACK LLC and contributors |
| **Website** | [radio2.org](https://radio2.org) |
| **Repository** | [github.com/Tend-Stack/radio2](https://github.com/Tend-Stack/radio2) |
| **Schema base URL** | `https://radio2.org/schema/v0.2/` |

## Start here

| If you are | Read |
| --- | --- |
| A station or publisher | [[Radio 2.0]], [[Manifest]], [[Create a manifest]], [[Discovery]], then [[Conformance]]. The [guide for publishers](https://radio2.org/publishers/) is on the site. |
| A player or directory developer | [[Discovery]], [[Verification and ownership]], [[Live events]], [[Caching and security]]. See the [guide for players](https://radio2.org/players/). |
| An implementer | [[Reference implementation]], [[radio2 command line tool]], [[Conformance]], [[Implementations]] |
| A contributor | [[Governance]], [[Open questions]], [[Versioning and releases]], [[Maintainer guide]] |
| New to the idea | [[Radio 2.0]], [[History]], [[FAQ]], [[Glossary]] |

## Article index

**Overview**
- [[Radio 2.0]]: goals, principles and how the pieces fit.
- [[History]]: where the standard came from.
- [[Relationship to Podcasting 2.0]]
- [[ICY metadata and existing streams]]
- [[Glossary]] and [[FAQ]]

**The manifest**
- [[Manifest]]
- [[Streams]]: formats, defaults and over-the-air services.
- [[Contact]]
- [[Visual radio]]

**Discovery and identity**
- [[Discovery]]
- [[GUID]]
- [[Verification and ownership]]
- [[Caching and security]]

**Live data**
- [[Live events]]
- [[Event types]]
- [[Schedule]]

**Money**
- [[Value for value]]

**Implementations and tools**
- [[Implementations]]
- [[Reference implementation]]
- [[radio2 command line tool]]
- [[Create a manifest]]
- [[Conformance]]
- [[Stations]]
- [[Brand and badges]]

**Project**
- [[Open questions]]
- [[Versioning and releases]]
- [[Governance]]
- [[Maintainer guide]]

Documentation on radio2.org: [specification](https://radio2.org/specification/), [schemas](https://radio2.org/schemas/), [examples](https://radio2.org/examples/), [changes](https://radio2.org/changes/), [blog](https://radio2.org/blog/) ([Atom feed](https://radio2.org/blog/feed.xml)).

## Taking part

- **Questions and ideas:** [Discussions](https://github.com/Tend-Stack/radio2/discussions).
- **Proposals, bugs and implementation reports:** [open an issue](https://github.com/Tend-Stack/radio2/issues/new/choose); each kind has its own form.
- **Security problems:** report them privately under [Security](https://github.com/Tend-Stack/radio2/security/advisories/new), never in a public issue.
- How changes are reviewed and merged is in [CONTRIBUTING.md](https://github.com/Tend-Stack/radio2/blob/main/CONTRIBUTING.md) and on [[Governance]].

Editing this wiki is limited to people with write access to the repository. To add or correct something, open an issue or a discussion and a maintainer will update the page.
