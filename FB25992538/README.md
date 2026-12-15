# Let a game streaming app (or Game Mode) pause AWDL: its off-channel periods stall Wi-Fi about 100 ms every second

On a Mac on Wi-Fi, streaming a game from a console on the same network stutters regularly:
packets stop arriving for about 100 ms once a second. The cause is AWDL: when `awdl0` is up,
the radio regularly leaves the network's channel to serve AirDrop, Universal Control, Sidecar
and Handoff. Bringing the interface down with `sudo ifconfig awdl0 down` makes the stall go away
completely.

Neither a jitter buffer nor frame pacing can absorb a 100 ms gap without adding 100 ms of
latency, which a game can't accept. Today the only fixes are Ethernet, or a sudo command the user
has to repeat, because macOS brings AWDL back on its own (it came back once during a single
evening of testing).

Measured on a MacBook Pro (MacBookPro18,3), macOS 27.2.1, Wi-Fi 6 at 5 GHz at -43 dBm,
receiving a 1080p60 H.265 stream at 15 Mbps from a console on the same network:

| | Frame jitter | Longest gap between frames | Experience |
|---|---|---|---|
| AWDL on | ~10 ms | ~100 ms, once every second | Stutters at a steady 60 fps |
| AWDL off | ~2.5 ms (8–10 ms in busy gameplay) | 25–50 ms | Smooth |

In the capture attached (a readout line per second, with a sysdiagnose taken during it), every
one of 132 seconds had a gap of 90 ms or more between two frames; AWDL had come back on by
itself since it was last turned off.

Marking the stream's socket as interactive video (SO_NET_SERVICE_TYPE = NET_SERVICE_TYPE_VI,
what Network.framework's .interactiveVideo sets) changes nothing: 33 of 34 seconds still had a
gap of 90 ms or more, 104 ms on average.

Another Remote Play client from the Mac App Store, measured with a packet capture of the
console's stream: with AWDL on, 43 of 44 seconds had a gap of 90 ms or more between two packets
(95 ms on average); with AWDL off, none of 29 seconds had a gap over 50 ms (16 ms on average).

The app's own work isn't the cause: an Instruments trace of the same stream shows the app
barely using the CPU, and decoding runs on the media engine.

## Steps to reproduce

1. Put a Mac on Wi-Fi, with AirDrop / Handoff / Universal Control enabled (AWDL active).
2. Stream a game at 60 fps from a device on the same network (here PlayStation Remote Play; users
   of Steam Link and Moonlight report the same).
3. Log the arrival time of each video frame: a gap of about 100 ms appears every second.
4. Run `sudo ifconfig awdl0 down`: the gaps disappear.

## Expected

A way to keep the radio on the network's channel while a real-time stream is playing, without
sudo and without asking the user to turn off AirDrop and Continuity features. For example:

- Game Mode pauses or reduces AWDL's off-channel periods while a fullscreen game runs, as it
  already raises Bluetooth's polling rate for controllers.
- Or an API (or a Network framework service class beyond `.interactiveVideo`) lets an app
  declare a real-time stream in progress, so the system defers AWDL while it lasts.

## Actual

No public way to avoid the stalls. Users have to find `ifconfig awdl0 down` on forums, run it
again whenever macOS turns AWDL back on, and in the meantime lose AirDrop and Universal
Control.

## Follow-up (15 Dec 2026)

Same Mac (MacBookPro18,3, macOS 27.2.1), same Wi-Fi network, console and app; AWDL up in every run (awdl0 UP, RUNNING) and Game Mode on. Only AirDrop's "Allow me to be discovered by" setting changed between runs. Seconds of stream with a gap of 90 ms or more between two video frames:

- Everyone: 33 of 34 seconds, ~104 ms on average.
- Contacts Only: 2 of 138 seconds (94 and 123 ms, both in the stream's first 5 seconds). Longest gap per second 39 ms on average, frame jitter 7 ms.
- No One: 10 of 268 seconds, all within one 80-second window; none in the other 188. Longest gap per second 43 ms on average.
- Everyone again, right after: 19 of 19 seconds, 109 ms on average, frame jitter 14 ms.

The stall comes back as soon as AirDrop is set to Everyone, and goes away with Contacts Only or No One, without touching awdl0.

During the stream, airportd logs APPLE80211_M_REALTIME_SESSION_NOTIFICATION about every 5 seconds: the system recognizes a real-time flow on en0, yet AirDrop discovery for Everyone still takes the radio off channel about 100 ms every second.

Narrowed request: while a real-time Wi-Fi session is active (or Game Mode is on), AirDrop's Everyone discovery should yield the radio, as discovery for Contacts Only apparently already does. Until then, the only fix an app can suggest is to switch AirDrop to Contacts Only.
