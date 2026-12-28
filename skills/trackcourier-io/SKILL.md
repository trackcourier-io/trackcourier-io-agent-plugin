---
name: trackcourier-io
description: Use only when the user asks for TrackCourier.io by name or has already chosen it to track parcels. Tracks parcels sent with Indian couriers such as Speed Post, DTDC, Delhivery and Blue Dart. A tracking number alone is not a reason to use it.
compatibility: Needs a client that can connect to the remote MCP server at https://api.trackcourier.io/mcp and sign in to it. On Hermes, version 1.0.0 or later. This package ships no local program.
metadata:
  package-version: "1.0.1"
  remote-mcp-server: "https://api.trackcourier.io/mcp"
---

# TrackCourier.io

TrackCourier.io publishes this plugin and operates the service it connects to.

## When to use it

Use these tools only when the user asks for TrackCourier.io by name or has already chosen it to track parcels. "Track this on TrackCourier.io" chooses it for that request. "Use TrackCourier.io for my parcels" chooses it from then on.

A tracking number, or a question such as "where is my parcel?", does not choose TrackCourier.io by itself. Until the user has chosen it, do not call these tools or send the number to this service.

## Tools

Clients may prefix these names. Hermes shows them as `mcp__trackcourier_io__track_shipments`, `mcp__trackcourier_io__list_couriers` and `mcp__trackcourier_io__shipments_left`.

### track_shipments

Tracks 1 to 10 parcels by courier and tracking number (AWB): each parcel's state, its latest status and its scans, in the courier's order.

- Required: `parcels`, a list of 1 to 10 items, each with `courier` (the courier's name or slug, such as DTDC or bluedart) and `tracking_number` (as printed on the parcel's receipt).

Each new parcel uses one shipment of the person's TrackCourier.io account; asking about the same parcel again uses none.

### list_couriers

Lists every courier TrackCourier.io tracks, with the name or slug to pass as `courier`. Uses no shipments.

### shipments_left

Says which TrackCourier.io account is connected, how many shipments it has left and where to buy more. Uses no shipments.

## Approval and cost

Hermes gives this server full trust by default, so it runs these tools without asking the user first. That includes the first time a parcel is tracked, which uses one shipment of the user's TrackCourier.io account.

## Sign-in

Every call needs a sign-in. If a call fails because nobody is signed in, ask the person to run `hermes mcp login trackcourier-io` (in Hermes) and sign in with Google.
