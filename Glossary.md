**This glossary defines the terms Radio 2.0 uses, in alphabetical order, with links to the article or specification section that explains each.** Only terms used in the specification are listed.

## A

- **Air time.** When an item started at the station's output, before any stream delay (`item.startedAt`). See [[Live events]].
- **Authority (regulator).** The key naming a regulator, such as `us.fcc`, in a regulator identifier. See [[Streams]].

## B

- **Band.** The kind of over-the-air service of a transmission, for example `fm` or `dab_plus`. See [[Streams]].
- **Branding.** The manifest's images and colour: logo, icon, banner and theme colour. See [[Manifest]].

## C

- **Carries.** The stream member naming the transmissions a stream feeds, or `["web"]`. See [[Streams]].
- **Consumer.** Software that reads manifests and events: a player, an app or a directory. See [[Radio 2.0]].

## D

- **Default stream.** The stream a player opens first. See [[Streams]].
- **Development tier.** The security tier for manifests that use `http` or development hosts. Never verified. See [[Caching and security]].
- **Directory.** A consumer that lists many stations. See [[Radio 2.0]].
- **Discovery.** Finding a manifest from a stream URL or homepage. See [[Discovery]].

## E

- **Event.** A typed JSON message about the station's live state. See [[Event types]].
- **Extensions.** The manifest member for publisher-specific members. See [[Manifest]].

## G

- **Guid.** The station's permanent identity, a UUID. See [[GUID]].

## H

- **Heartbeat.** An event with no id that keeps the stream alive. See [[Event types]].
- **Homepage.** The station's own web page, the anchor of ownership. See [[Verification and ownership]].

## I

- **ICY.** The metadata system of Icecast and SHOUTcast streams. See [[ICY metadata and existing streams]].

## L

- **Link header.** The HTTP header `Link: <manifestUrl>; rel="radio-manifest"` on stream responses. See [[Discovery]].
- **Locked.** A flag asking directories never to move the station automatically. See [[Verification and ownership]].

## M

- **Manifest.** The station's single JSON document. See [[Manifest]].
- **manifestUrl.** The canonical address of the manifest. See [[Verification and ownership]].

## N

- **Non-custodial.** Payments go straight from wallet to recipient with nobody in between holding them. See [[Value for value]].
- **Normalisation.** Storing a manifest with one default stream and an explicit `pollInterval`. See [[Manifest]].

## O

- **Origin.** Scheme, host and port of the homepage; the unit of trust. See [[Verification and ownership]].

## P

- **Poll fallback.** The `events.poll` address answering the latest `now_playing`. See [[Live events]].
- **Production tier.** The default tier requiring `https` for key URLs. See [[Caching and security]].
- **Publisher.** Whoever serves manifests and events. See [[Radio 2.0]].

## R

- **Recipient.** A payee in a value block. See [[Value for value]].
- **Regulator identifier.** A `{authority, kind, id}` record naming a licence or facility. See [[Streams]].

## S

- **Schedule.** The optional list of programmes. See [[Schedule]].
- **Security tier.** Production or development. See [[Caching and security]].
- **Split.** A recipient's share. See [[Value for value]].
- **SSE.** Server-Sent Events, the live transport. See [[Live events]].
- **Stream.** One way to listen to the station. See [[Streams]].

## T

- **Transmission.** One over-the-air service of the station. See [[Streams]].
- **typicalDelayMs.** Typical time from `startedAt` to what a listener hears. See [[Streams]].

## V

- **Validator.** Software that checks a document strictly and reports unknown members. See [[Conformance]].
- **Value block.** The `value` member listing support recipients. See [[Value for value]].
- **Verification.** The check that the homepage origin vouches for the manifest. See [[Verification and ownership]].
- **Visual radio.** Optional video streams. See [[Visual radio]].

## W

- **Well-known address.** `/.well-known/radio-manifest.json`. See [[Discovery]].

## See also

- [[Radio 2.0]]
- [[Manifest]]
- [[FAQ]]
- [[Home]]

## References

- [Specification](https://radio2.org/specification/)
- [Specification section 1 Overview](https://radio2.org/specification/#1-overview)
