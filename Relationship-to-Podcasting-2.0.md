_This article explains part of Radio 2.0 in plain words. It is not normative: where it differs from the [specification](https://radio2.org/specification/), the specification is right._

**Radio 2.0 and Podcasting 2.0 are complementary: Podcasting 2.0 extends podcast RSS feeds, and Radio 2.0 describes a continuously live station in JSON.** Radio 2.0 reuses the Podcasting 2.0 value model, so apps that already pay podcasts can pay stations unchanged.

| | |
| --- | --- |
| **Defined in** | [Specification section 8](https://radio2.org/specification/#8-listener-support-value-for-value); README comparison |
| **Shared concept** | `podcast:value` and `podcast:valueRecipient` |
| **Related tag** | `podcast:liveItem` |
| **Open issue** | Embedding the manifest in RSS |
| **Status** | Draft |

## Comparison with liveItem

| | `podcast:liveItem` | Radio 2.0 manifest |
| --- | --- | --- |
| Unit | A live episode inside a podcast RSS feed, with `pending`, `live` or `ended` status | A station that is on continuously |
| Format | RSS/XML | JSON |
| What is playing | Not covered | Typed live events with air times |
| Finding it | Through the feed | From a stream URL or homepage |
| Support | `podcast:value` | The same model in JSON, plus live overrides until the next item |

The two work together. A station that also publishes a podcast feed can announce special broadcasts there with `liveItem`, and its manifest describes the station itself.

## What Radio 2.0 reuses

- **The value block.** `value` follows `<podcast:value>` and `<podcast:valueRecipient>`: recipient `type` (`node` or `lnaddress`), `customKey`, `customValue`, `suggested` and the `keysend` and `lnaddress` methods. The earlier `lnurl` method was dropped, and the `dynamic` recipient flag was replaced by whole-block overrides. See [[Value for value]].
- **The item-over-channel rule.** An item-level `value` replaces the manifest's, as in Podcasting 2.0.
- **The default stream rule.** `default` is modelled on `alternateEnclosure`, and the consumer rule for none or several defaults follows it.

## What Radio 2.0 adds

The `role` hint on recipients is added by this standard, and wallets must not send it. Live overrides last until the next `now_playing`. The manifest also adds identity, discovery and verification, which a podcast feed does not need in the same way.

## RSS embedding

An embedding of the manifest in RSS for podcast feeds is an open issue, and the 0.2.0 notes say it may come later. Nothing is defined today. See [[Open questions]].

## Music feeds

How to combine an artist's own value block, for example from a Podcasting 2.0 music feed, with a station's splits during a song is also open.

## See also

- [[Value for value]]
- [[Open questions]]
- [[Radio 2.0]]
- [[Event types]]
- [[History]]

## References

- [Specification 8.1 The value block](https://radio2.org/specification/#81-the-value-block) and [section 11](https://radio2.org/specification/#11-open-issues-for-this-draft)
- [README, How it relates to Podcasting 2.0 liveItem](https://github.com/Tend-Stack/radio2/blob/main/README.md)
- [Podcasting 2.0 namespace](https://github.com/Podcastindex-org/podcast-namespace)
