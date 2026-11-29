_This article explains part of Radio 2.0 in plain words. It is not normative: where it differs from the [specification](https://radio2.org/specification/), the specification is right._

**Create a manifest is the form on radio2.org that builds a Radio 2.0 manifest for a station and checks it with the reference validator, all inside the browser.** Nothing is uploaded, and there is no account and no tracking, as the page states.

| | |
| --- | --- |
| **Address** | [radio2.org/create](https://radio2.org/create/) |
| **Tabs** | "Full station file" and "Station ID only" |
| **Validator** | The reference validator compiled to WebAssembly |
| **Data** | Stays in the browser; the draft is saved in browser storage |
| **Needs** | JavaScript |

## What it does

You fill in a form and get a valid `radio-manifest.json`, then see how to publish it on your own site. The page runs the same validator as the Go library, compiled to WebAssembly, so the result matches the reference implementation (see [[Reference implementation]]). Your draft is saved in the browser as you type, and "Start over" clears it.

## Tab: Full station file

The form has sections that follow the manifest:

- **Station**: name, tagline, description, homepage, language, country, genres and logo.
- **On air**: web only, or also on air, with a way to add transmissions (see [[Streams]]).
- **Streams**: add as many streams as you need.
- **Live now playing** (optional): the events endpoint, poll URL and poll interval (see [[Live events]]).
- **Schedule** (optional): schedule JSON URL, iCal URL and time zone (see [[Schedule]]).
- **Social media and links** (optional).
- **Contact** (optional): included only if you tick the box (see [[Contact]]).
- **Advanced: listener support** (optional): the value block (see [[Value for value]]).

An "Import a manifest" button loads an existing manifest, pasted or from a file. Members the form has no field for are kept.

## Tab: Station ID only

If you write your manifest by hand, the one thing you need is a Station ID, the [[GUID]]. This tab makes one in your browser, with Copy and "Make another" buttons. It reminds you to create it once and keep it forever, never to copy one from an example or another station, and that it is not a secret. radio2.org does not issue or record IDs. The tab also shows how to paste the ID into your manifest.

Without JavaScript the page explains that any standard UUID generator works.

## After the form

The page shows how to publish the file on your own domain. The usual steps are to serve it at the well-known path and add the HTML link and the `Link` header; see [[Discovery]] and the [guide for publishers](https://radio2.org/publishers/). Then check the live file with `radio2 validate`; see [[radio2 command line tool]].

## See also

- [[Manifest]]
- [[GUID]]
- [[Reference implementation]]
- [[radio2 command line tool]]
- [[Discovery]]

## References

- [radio2.org/create](https://radio2.org/create/)
- [Guide for publishers](https://radio2.org/publishers/)
- [site/internal/site/assets/create.html](https://github.com/Tend-Stack/radio2/blob/main/site/internal/site/assets/create.html), [create.js](https://github.com/Tend-Stack/radio2/blob/main/site/internal/site/assets/create.js)
- [site/internal/wasm/validate.go](https://github.com/Tend-Stack/radio2/blob/main/site/internal/wasm/validate.go)
