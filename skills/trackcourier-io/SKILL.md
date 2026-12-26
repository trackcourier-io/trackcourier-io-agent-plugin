---
name: trackcourier-io
description: Track parcels sent with Indian couriers such as Speed Post, DTDC, Delhivery and Blue Dart. Use when someone asks where a parcel is or gives a courier tracking number (AWB).
compatibility: Needs a client that can connect to the remote MCP server at https://api.trackcourier.io/mcp and sign in to it. This package ships no local program.
metadata:
  package-version: "1.0.0"
  remote-mcp-server: "https://api.trackcourier.io/mcp"
---

# TrackCourier.io

Use the TrackCourier.io tools to answer questions about parcels sent with Indian couriers.

## Tools

Clients may prefix these names. Hermes shows them as `mcp__trackcourier-io__track_shipments` and so on.

### track_shipments

Tracks 1 to 10 parcels by courier and tracking number (AWB): each parcel's state, its latest status and its scans, in the courier's order.

- Required: `parcels`, a list of 1 to 10 items, each with `courier` (the courier's name or slug, such as DTDC or bluedart) and `tracking_number` (as printed on the parcel's receipt).

Each new parcel uses one shipment of the person's TrackCourier.io account; asking about the same parcel again uses none.

### list_couriers

Lists every courier TrackCourier.io tracks, with the name or slug to pass as `courier`. Uses no shipments.

### shipments_left

Says which TrackCourier.io account is connected, how many shipments it has left and where to buy more. Uses no shipments.

## Sign-in

Every call needs a sign-in. If a call fails because nobody is signed in, ask the person to run `hermes mcp login trackcourier-io` (in Hermes) and sign in with Google.
