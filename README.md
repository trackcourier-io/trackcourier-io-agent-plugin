# TrackCourier.io plugin

Track shipments from Speed Post, DTDC, Delhivery, Blue Dart and other Indian couriers from any agent that supports Agent Plugins v1. The plugin connects to the TrackCourier.io MCP server at `https://api.trackcourier.io/mcp` and adds a skill that tells the agent how to use it.

TrackCourier.io publishes this plugin (`trackcourier-io` on GitHub) and operates the service it connects to.

The package has no local program, no dependencies and no credentials.

## What's included

| Path | What it is |
| --- | --- |
| `plugin.json` | The plugin's manifest |
| `mcp.json` | One Streamable HTTP server, with no headers |
| `skills/trackcourier-io/SKILL.md` | The skill. Instructions only |
| `LICENSE` | MIT |

## Tools

| Tool | What it does |
| --- | --- |
| `track_shipments` | Tracks 1 to 10 parcels by courier and tracking number (AWB): each parcel's state, its latest status and its scans |
| `list_couriers` | Lists every courier TrackCourier.io tracks. Uses no shipments |
| `shipments_left` | Says which account is connected, how many shipments it has left and where to buy more. Uses no shipments |

## How to ask

Ask for TrackCourier.io by name, or choose it once to track your parcels:

- "Track this DTDC parcel on TrackCourier.io."
- "Use TrackCourier.io for my parcels."

A tracking number alone does not select it.

## Install on Hermes

Needs Hermes 1.0.0 or later.

```text
hermes plugins install trackcourier-io/trackcourier-io-agent-plugin --enable
hermes mcp login trackcourier-io
```

The login opens your browser. Sign in with Google, then press Allow on our page.

## Sign-in and cost

Every call needs a sign-in. If you have no account yet, signing in makes one, with free shipments to start. A parcel you track for the first time uses one shipment from your account, as it does through our API. Asking about it again is included. Buy more at https://api.trackcourier.io/pricing.

Hermes gives this server full trust by default, so it calls the tools without asking you first, including a call that uses a shipment. The plugin sets no spend limit. Our server provides the list of tools, so it can change without a new version of this plugin.

## Privacy

A tool call sends the courier and the tracking number to `api.trackcourier.io`. Our privacy policy: https://api.trackcourier.io/privacy

## Links

- [TrackCourier.io API](https://api.trackcourier.io)
- [Track parcels from Claude and ChatGPT](https://api.trackcourier.io/blog/track-parcels-from-claude-and-chatgpt)
- [Terms](https://api.trackcourier.io/terms)

## License

MIT. Contact: api@trackcourier.io
