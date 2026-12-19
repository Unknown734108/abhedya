# ABHEDYA — Silence Is The Alarm

A distributed women's safety net based on **continuous proof of safety**.

Existing safety tools need the victim to press, tap or call at the exact moment
of danger — exactly when she may be unable to. A single phone or device can
also be taken, switched off or destroyed, and then no alert ever goes out.

ABHEDYA flips the logic: safety is proved continuously by a heartbeat token
talking to nearby mesh nodes. **Silence — not a button press — is the alarm.**
If the heartbeat stops, the mesh itself raises the alert. Nodes relay for each
other, so destroying one node cannot silence the net, and no phone or internet
is needed for the local alert.

## How it works

1. A BLE heartbeat token continuously proves safety to nearby ESP32-class mesh nodes.
2. Nodes relay heartbeats peer-to-peer, so coverage does not depend on one device.
3. If the heartbeat stops (fall + stillness, token removed, phone taken),
   the mesh raises a local alert by itself.
4. Destroying or blocking one node cannot silence the net — other nodes relay.

## Repository contents

- `prototype/index.html` — working interactive prototype simulator with
  6 tested scenarios: Normal, Fall + Stillness, Token in Steel Box,
  Destroy a Node, Silent Double-Tap, Phone Taken.
  Open it in any browser to run the demo.
- `docs/architecture.md` — system architecture, node roles and alert logic.
- `docs/parts-list.md` — student-prototype parts list (~₹3,200 for 3 nodes).

## Current status

Working interactive prototype (6 scenarios). Physical hardware build is the
next step: ESP32-class mesh nodes + BLE heartbeat token, parts cost ~₹3,200
for a 3-node setup.

## Applications

Hostels, campuses, workplaces, public transport routes and residential areas —
anywhere a low-cost safety net can protect people even when they cannot reach
a phone.

---

Built by Himanshu Raj, Sandip University, Sijoul (Madhubani, Bihar).
Submitted to CodeWarriors India 2026 and BUILDFEST 2026 (Domain 07: Social Impact Tech).
