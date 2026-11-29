_This article explains part of Radio 2.0 in plain words. It is not normative: where it differs from the [specification](https://radio2.org/specification/), the specification is right._

**The open questions are the items section 11 of the Radio 2.0 specification lists as undecided in this draft.** They are the places where feedback is most useful. Each is described here with the problem and its current state.

| | |
| --- | --- |
| **Defined in** | [Specification section 11](https://radio2.org/specification/#11-open-issues-for-this-draft) |
| **Items** | Five |
| **Where to discuss** | [GitHub Discussions](https://github.com/Tend-Stack/radio2/discussions) |
| **Status** | Draft |

## Provisional registrations

**Problem.** The media type `application/radio-manifest+json`, the link relation `radio-manifest` and the well-known name `radio-manifest.json` are provisional. **Current state.** The spec says they will be registered with IANA once the public name is chosen, and may change with it. Nothing is registered yet. Because consumers must also accept `application/json`, a plain JSON server still works. See [[Discovery]] and [[Manifest]].

## Artist value blocks during a song

**Problem.** An artist may have their own value block, for example in a Podcasting 2.0 music feed. How should it combine with a station's splits while that song plays? **Current state.** Not decided. Today a live override replaces the whole block and lasts until the next `now_playing`. See [[Value for value]].

## Visual radio delivery

**Problem.** Video is optional, and no delivery or synchronisation rules exist. **Current state.** The `videoStreams` fields exist, and consumers may ignore them. See [[Visual radio]].

## RSS embedding

**Problem.** Podcast feeds are RSS. A way to carry the manifest inside RSS might help stations that already have a feed. **Current state.** Nothing is defined. See [[Relationship to Podcasting 2.0]].

## Sister channels

**Problem.** A broadcaster with several stations has several manifests, because one manifest holds one programme. Players cannot offer them together. **Current state.** The spec suggests, as an example only, a `related` list of other stations' `guid` and `manifestUrl`. It is not part of the schema. See [[Streams]].

## How to take part

Open a thread in Discussions, or open a proposal using an issue form. A change to the data model or a MUST rule stays open for comment for at least 30 days. See [[Governance]].

## See also

- [[Governance]]
- [[Versioning and releases]]
- [[Value for value]]
- [[Visual radio]]
- [[FAQ]]

## References

- [Specification section 11 Open issues for this draft](https://radio2.org/specification/#11-open-issues-for-this-draft)
- [CONTRIBUTING.md](https://github.com/Tend-Stack/radio2/blob/main/CONTRIBUTING.md)
- [Discussions](https://github.com/Tend-Stack/radio2/discussions)
