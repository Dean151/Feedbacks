# GCDualSenseAdaptiveTrigger: allow setting the trigger effect from raw parameters, for streamed and ported games

`GCDualSenseAdaptiveTrigger` offers a fixed set of effects (feedback, weapon, vibration and
their multi-position variants), each described by normalized parameters. That fits a game
designed around those effects. It doesn't fit an app that receives trigger effects already
written for the controller:

- A **game streaming client** (console remote play, PC streaming). The host sends each trigger's
  effect as the controller's own parameters: a mode byte, then 10 parameter bytes. The client
  has to decode them, guess the matching Apple mode and convert the values to normalized
  floats. Any mode without an Apple equivalent is dropped, and the translation isn't lossless
  (for example, a strength on 3 bits becomes a float, and the vibration frequency in hertz
  becomes a normalized value whose scale isn't documented).
- A **port of a game** whose trigger effects were authored for the controller's native format.

On a Mac, with the DualSense plugged in by USB, an app can bypass the framework and send the
same bytes in an IOKit HID output report: there, the streamed effects feel the way they do on the
console. Over Bluetooth on iOS and iPadOS, the Game Controller framework is the only way in, so
the same app can't reproduce the effects faithfully.

## Expected

A way to set a trigger's effect from raw parameters, for example
`setModeRaw(mode: UInt8, parameters: Data)` on `GCDualSenseAdaptiveTrigger`, with the framework
sending them to the controller as they are. Failing that: documentation of how the normalized
parameters map to the controller's (in particular, the vibration frequency in hertz).

## Actual

Effects outside Apple's set can't be reproduced, and the others are approximated through an
undocumented conversion.
