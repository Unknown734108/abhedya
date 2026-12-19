# ABHEDYA Architecture

## Core principle

Continuous proof of safety. The system does not wait for an SOS; it listens
for a heartbeat, and treats **silence as the alarm**.

## Components

| Component | Role |
|---|---|
| Heartbeat token | BLE token carried by the user; broadcasts a signed heartbeat at a fixed interval |
| Mesh node | ESP32-class node; receives heartbeats, relays them peer-to-peer, raises local alert on silence |
| Alert output | Local buzzer/light on nodes; optional gateway node forwards to phone/internet when available |

## Alert logic

- Heartbeat received within the expected window → normal state.
- Heartbeat missing beyond the silence threshold → nodes confirm with each
  other (quorum) before alerting, to avoid false alarms from momentary
  signal loss.
- Fall + stillness pattern from the token → immediate alert path.
- Silent double-tap on the token → manual silent trigger.
- One node destroyed/blocked → remaining nodes keep relaying; the net
  cannot be silenced by removing a single node.

## Why mesh

- No single point of failure: no one phone, app or node to take away.
- Works locally without phone or internet for the first alert.
- Low cost: ESP32-class nodes, ~₹3,200 for a 3-node student prototype.

## Prototype

`prototype/index.html` simulates the 3-node mesh and 6 scenarios:
Normal, Fall + Stillness, Token in Steel Box, Destroy a Node,
Silent Double-Tap, Phone Taken.
