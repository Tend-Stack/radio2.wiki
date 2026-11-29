Software that publishes, reads or validates Radio 2.0 manifests. Only software that exists and can be used today is listed; planned work goes in a discussion until it ships.

To add yours, use the [implementation report form](https://github.com/Tend-Stack/radio2/issues/new?template=implementation.yml). Tell us what worked and what was hard: those reports shape the next draft.

## Reference implementation

Maintained in this repository, MIT licensed.

| Name | Kind | Spec version | What it does |
| --- | --- | --- | --- |
| [`manifest`](https://github.com/Tend-Stack/radio2/tree/main/manifest) (Go) | Library | 0.2.4-draft | Parses and validates manifests, events and schedules against the schemas and the rules a schema cannot express; normalises defaults. |
| [`discover`](https://github.com/Tend-Stack/radio2/tree/main/discover) (Go) | Library | 0.2.4-draft | Finds a manifest from a homepage or a stream URL, applies the section 4 verification rule and the section 10.2 limits. |
| [`radio2`](https://github.com/Tend-Stack/radio2/tree/main/cmd/radio2) | Command line tool | 0.2.4-draft | `radio2 validate <file or url>` and `radio2 discover <homepage or stream url>`. Install with `go install github.com/Tend-Stack/radio2/cmd/radio2@latest` or download a binary for Linux, macOS or Windows from [Releases](https://github.com/Tend-Stack/radio2/releases). |
| [Create a manifest](https://radio2.org/create/) | Web tool | 0.2.4-draft | Builds a manifest in the browser and checks it with the reference validator compiled to WebAssembly. Nothing is uploaded. |

## Publishers

Streaming servers, automation systems and hosting platforms that publish a manifest for their stations.

_None listed yet._

## Players and directories

Apps, web players and station directories that read manifests.

_None listed yet._

## Other libraries and tools

Libraries in other languages, validators, test tools.

_None listed yet._

## See also

- [[Reference implementation]]
- [[radio2 command line tool]]
- [[Conformance]]
- [[Glossary]]
