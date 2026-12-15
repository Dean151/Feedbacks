# Let apps play audio-based haptics on a DualSense (as a waveform), over Bluetooth too

The DualSense's haptics are voice-coil actuators driven by an audio waveform. Games written for
it, and game streaming hosts, produce haptics as audio: a game console streaming with Remote
Play sends them as 16-bit stereo PCM at 3 kHz, one channel per handle, in 10 ms frames.

An app can't play that waveform through the Game Controller framework. The only route is
`GCDeviceHaptics` → `CHHapticEngine`, so a streaming client reduces each 10 ms frame to one
loudness value per handle and drives a continuous haptic event with it. The texture that makes
the DualSense's haptics distinctive (the frequencies, the clicks, surface effects) is lost: what
remains is rumble.

Plugged in by USB, the DualSense shows up as a 4-channel audio device (on a Mac, once set to
4 channels in Audio MIDI Setup). An app that sends the waveform to channels 3 and 4 gets the
haptics exactly as the console plays them, and the difference with the Core Haptics
approximation is plain to feel. Over Bluetooth, the way most people use the controller, no such
route exists, and on iPhone the cable isn't practical while playing.

## Expected

One of:

- A way to play an audio buffer or stream on a DualSense's actuators, for example an
  `AVAudioNode` or an audio unit exposed by `GCDeviceHaptics` for each locality, that works over
  Bluetooth as well as USB.
- Or `CHHapticEngine` playback of `CHHapticAudioResource`-like waveforms on a controller's
  actuators, with low enough latency to feed live 10 ms frames.

## Actual

Over Bluetooth, only Core Haptics events can drive a DualSense's haptics from an app, so
audio-based haptics from games and streaming hosts can only be approximated as rumble.
