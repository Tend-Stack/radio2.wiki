_This article explains part of Radio 2.0 in plain words. It is not normative: where it differs from the [specification](https://radio2.org/specification/), the specification is right._

**Radio 2.0 is versioned as a draft: while the version starts with `0.`, any release may change anything.** The current version is 0.2.4-draft. Manifests declare `"specVersion": "0.2"`, and the schemas live under a versioned address.

| | |
| --- | --- |
| **Current version** | 0.2.4-draft |
| **Manifest value** | `"specVersion": "0.2"` |
| **Schema base URL** | `https://radio2.org/schema/v0.2/` |
| **Releases** | [v0.2.4-draft](https://github.com/Tend-Stack/radio2/releases/tag/v0.2.4-draft) (pre-release), with command line binaries for Linux, macOS and Windows |
| **Supported** | Only the `main` branch while the version starts with `0.` |

## What the numbers mean

The specification says draft revisions of 0.2 change no wire format. That is why `0.2.1-draft` to `0.2.4-draft` all use `"specVersion": "0.2"`. A draft revision may still add rules, examples, tests or clarifications; see [[History]] for what each did.

The version was reset to 0.2.0-draft because nothing had been implemented against the earlier 1.1.0 draft, and a 1.x number promised stability that did not exist.

## Rules from CONTRIBUTING

- While the version starts with `0.`, any release may change anything. Each release lists its changes.
- After 1.0, a minor version only adds optional members. Anything else needs a new major version.

This is the policy the project states. There is no 1.0 yet.

## Schema addresses

The three schemas have `$id` addresses under `https://radio2.org/schema/v0.2/`: `manifest.schema.json`, `event.schema.json` and `schedule.schema.json`. The website serves them there. The `v0.2` in the path follows the manifest's `specVersion`, not the draft revision.

## Strict validators, lenient consumers

The split in the specification is what lets later minor versions work: a consumer ignores members it does not know, while a validator checking a document against one version reports them. See [[Manifest]].

## Releases

Each draft of the specification is tagged in Git with its version, for example `v0.2.4-draft`. The tag is valid SemVer, so Go modules accept it, and `go install github.com/Tend-Stack/radio2/cmd/radio2@latest` installs the newest draft. Pushing a tag runs the release workflow: it tests the code, builds the `radio2` tool for Linux, macOS and Windows (amd64 and arm64), publishes the archives with a `SHA256SUMS` file and build provenance, and uses the matching section of `CHANGES-FROM-DRAFT.md` as the release notes. Drafts are marked as pre-releases. All releases are on the [releases page](https://github.com/Tend-Stack/radio2/releases); the steps for maintainers are in [RELEASING.md](https://github.com/Tend-Stack/radio2/blob/main/RELEASING.md).

Copies of the repository and this wiki are kept by [Software Heritage](https://archive.softwareheritage.org/browse/origin/?origin_url=https://github.com/Tend-Stack/radio2), the long-term archive of public source code. The names in the specification (media type, link relation and well-known name) are provisional; see [[Open questions]].

## Where changes are listed

Each draft's changes are in the changes document on the site and in the repository file `CHANGES-FROM-DRAFT.md`, newest first.

## See also

- [[History]]
- [[Governance]]
- [[Open questions]]
- [[Reference implementation]]
- [[Manifest]]

## References

- [Specification header](https://radio2.org/specification/#radio-20-station-manifest)
- [Changes](https://radio2.org/changes/)
- [CONTRIBUTING.md](https://github.com/Tend-Stack/radio2/blob/main/CONTRIBUTING.md), [SECURITY.md](https://github.com/Tend-Stack/radio2/blob/main/SECURITY.md)
- [schema/](https://github.com/Tend-Stack/radio2/tree/main/schema)
