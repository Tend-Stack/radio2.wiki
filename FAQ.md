_This article explains part of Radio 2.0 in plain words. It is not normative: where it differs from the [specification](https://radio2.org/specification/), the specification is right._

**This FAQ collects short answers that belong to the wiki; the main FAQ is on radio2.org.** Read the [FAQ on radio2.org](https://radio2.org/faq/) first. It answers whether the standard is finished, who is behind it, where the schemas live, whether you must replace ICY, and how payments work. This page adds questions about the wiki and the project.

| | |
| --- | --- |
| **Main FAQ** | [radio2.org/faq](https://radio2.org/faq/) |
| **Questions go to** | [Discussions](https://github.com/Tend-Stack/radio2/discussions) |
| **Status** | Draft; answers drawn from project documents |

## Is there a library in my language?

Only Go today. The repository has a Go library and command line tool; see [[Reference implementation]]. There are no SDKs in other languages yet. The [[Implementations]] page lists software as it appears. If you write one, use the implementation report form on GitHub. You can use the published JSON Schemas with any JSON Schema validator for the schema part.

## Can I list my station?

Yes, on the [[Stations]] page, once your manifest validates and is served from your own homepage origin. Open a discussion with the homepage and manifest URL. Validate first with the [[radio2 command line tool]] or [[Create a manifest]].

## How do I publish a manifest?

Build one with [[Create a manifest]] or write it by hand, create your own [[GUID]], serve it at `/.well-known/radio-manifest.json` on your homepage origin, and add the other [[Discovery]] routes your hosting allows. The [guide for publishers](https://radio2.org/publishers/) walks through it.

## How do I propose a change?

Open an issue, or send a pull request for small fixes. Data-model and MUST changes stay open at least 30 days. See [[Governance]].

## Is the standard stable?

No. It is a working draft, and any release may change anything while the version starts with `0.`. See [[Versioning and releases]].

## Do I have to change my stream?

No. See [[ICY metadata and existing streams]].

## Where do the schemas live?

At their `$id` addresses under `https://radio2.org/schema/v0.2/`. See [[Versioning and releases]].

## Can the wiki be edited by anyone?

Only people with write access can edit it. Others open an issue or discussion.

## How do I report a security problem?

Privately, through the repository's Security tab. See [[Caching and security]].

## What is not decided yet?

See [[Open questions]].

## See also

- [[Radio 2.0]]
- [[Glossary]]
- [[Governance]]
- [[Open questions]]
- [[Stations]]

## References

- [FAQ on radio2.org](https://radio2.org/faq/)
- [CONTRIBUTING.md](https://github.com/Tend-Stack/radio2/blob/main/CONTRIBUTING.md)
- [SUPPORT.md](https://github.com/Tend-Stack/radio2/blob/main/SUPPORT.md)
