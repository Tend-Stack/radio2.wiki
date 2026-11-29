_This article explains part of Radio 2.0 in plain words. It is not normative: where it differs from the [specification](https://radio2.org/specification/), the specification is right._

**Live events are the typed JSON messages with which a Radio 2.0 station tells players what is playing and which show is on, sent over Server-Sent Events with a polling fallback.** They carry the air time of each item, so a player can show a title when the listener actually hears it.

| | |
| --- | --- |
| **Defined in** | [Specification section 5](https://radio2.org/specification/#5-live-events) |
| **Manifest member** | `events` with `sse`, `poll`, `pollInterval` |
| **Transport** | Server-Sent Events (`text/event-stream`); JSON poll as fallback |
| **Schema** | `https://radio2.org/schema/v0.2/event.schema.json` |
| **Size limit** | 64 KiB per event |
| **Status** | Draft |

## Transport

When the manifest has an `events` object, both addresses must work. `events.sse` is an SSE stream. `events.poll` answers the latest `now_playing` event as a JSON document. Every event is a JSON object valid against the event schema and sent as one SSE message whose `event` field equals the object's `type` and whose `id` field equals its `id`. URLs inside events may be relative and resolve against the address the event came from.

## Common members

- `type`: one of the types on [[Event types]].
- `id`: required except on `heartbeat`; unique within the stream, 1 to 128 printable ASCII characters. Consumers treat it as opaque.
- `sentAt`: when the publisher sent the event.

## Air time and delay

`item.startedAt` is the air time: when the item started at the station's output, before any stream delay. A player should show an item at `startedAt` plus the stream's `typicalDelayMs`, or plus its own measured delay. Players of `hls` and `ll-hls` streams should instead match `startedAt` against `EXT-X-PROGRAM-DATE-TIME` when the playlist carries it. This is why a player can show a title when it is heard, not seconds early.

## Heartbeat and reconnecting

A publisher must send an SSE message or comment at least every 30 seconds. A `heartbeat` event is recommended, because browser `EventSource` clients cannot see comments. A consumer should reconnect after 60 seconds without any message. A publisher should send an SSE `retry` field.

## Resume

A reconnecting consumer sends the last `id` it received in `Last-Event-ID`. The publisher must then either send every event after that id that it still holds, or send the current state as one `now_playing`. If the id is the newest, it may send nothing until the next change. A consumer must treat any `now_playing` as the complete current state.

## Poll fallback

`events.poll` returns the same object as the latest `now_playing`, with an `ETag` that changes when the event does, and answers 304 to `If-None-Match`. `events.pollInterval` (5 to 300 seconds, default 15) says how often to ask. A consumer must not poll more often than every 5 seconds. The poll address should carry a `max-age` of at most 5 seconds.

## Privacy rules

- A publisher must not announce items that have not started. There is no "next" in this version, because stations often must not reveal coming songs.
- `listeners` is optional, and a publisher that does not show its listener count elsewhere must leave it out.
- The event stream must not be cached.

## Example

```json
{
  "type": "now_playing",
  "id": "k3x9-1042-1",
  "sentAt": "2026-12-01T19:12:04.120Z",
  "item": {
    "kind": "song",
    "title": "Starlight Horizon",
    "artists": ["Nova Pulse"],
    "startedAt": "2026-12-01T19:12:04.000Z",
    "durationMs": 210000
  },
  "live": true,
  "onAir": true,
  "show": { "title": "The Chillout Lounge", "presenters": ["Alex Vance"] }
}
```

## See also

- [[Event types]]
- [[Streams]]
- [[Schedule]]
- [[Caching and security]]
- [[Value for value]]

## References

- [Specification 5.1 Transport](https://radio2.org/specification/#51-transport), [5.2 Common members](https://radio2.org/specification/#52-common-members), [5.4 Timing](https://radio2.org/specification/#54-timing), [5.5 Resume](https://radio2.org/specification/#55-resume), [5.6 Poll fallback](https://radio2.org/specification/#56-poll-fallback)
- [event.schema.json](https://github.com/Tend-Stack/radio2/blob/main/schema/event.schema.json)
- [examples/events/](https://github.com/Tend-Stack/radio2/tree/main/examples/events)
