_This article explains part of Radio 2.0 in plain words. It is not normative: where it differs from the [specification](https://radio2.org/specification/), the specification is right._

**Visual radio in Radio 2.0 is an optional list of video streams that a station can publish next to its audio, with delivery and synchronisation rules deferred to a later version.** The fields exist so that stations can describe video now. Nothing else in the standard depends on them.

| | |
| --- | --- |
| **Defined in** | [Specification section 9](https://radio2.org/specification/#9-visual-radio-optional-delivery-deferred) |
| **Manifest member** | `videoStreams` |
| **Required** | No |
| **Delivery rules** | Not defined in this version |
| **Status** | Draft; open issue |

## Members

Each video stream has `id`, `url`, `mimeType` and `protocol` (all required; `protocol` is `whep`, `ll-hls` or `hls`). Optional members are `kind` (`studio_camera`, `visualizer` or `screen`), `width`, `height`, `frameRate`, `syncStreamId`, `typicalDelayMs` and `default`.

`syncStreamId` names the audio stream the video is timed with. `whep` means the WebRTC-HTTP Egress Protocol, which the spec describes as still an IETF draft. `ll-hls` means Low-Latency HLS as described in a draft.

## Rules that exist

- `default` follows the rule for audio streams among the video streams: one default, first wins if several, first stream if none. A normalising consumer sets exactly one.
- A `syncStreamId` that names no stream in `streams` is an error for a validator. A consumer ignores it and plays the video unsynchronised (`manifest--video-sync-stream-missing.json` fails).

## What is deferred

The version sets no delivery or synchronisation rules. A consumer may ignore `videoStreams` entirely. Earlier, `whep` was removed from the audio stream protocols, and video was kept as optional fields because nothing in the version depends on it. Delivery and synchronisation are listed in [[Open questions]].

```json
{
  "id": "studio",
  "url": "https://stream.dune.example.com/video/studio.m3u8",
  "mimeType": "application/vnd.apple.mpegurl",
  "protocol": "ll-hls",
  "kind": "studio_camera",
  "width": 1280,
  "height": 720,
  "syncStreamId": "hls",
  "default": true
}
```

The resolution is now two numbers, `width` and `height`, because they are unambiguous; the earlier `resolution` and `aspectRatio` members were replaced.

## See also

- [[Streams]]
- [[Manifest]]
- [[Open questions]]
- [[Live events]]
- [[History]]

## References

- [Specification section 9 Visual radio](https://radio2.org/specification/#9-visual-radio-optional-delivery-deferred) and [section 11](https://radio2.org/specification/#11-open-issues-for-this-draft)
- [examples/manifest-full.json](https://github.com/Tend-Stack/radio2/blob/main/examples/manifest-full.json)
- [CHANGES-FROM-DRAFT.md](https://github.com/Tend-Stack/radio2/blob/main/CHANGES-FROM-DRAFT.md)
