# Hyperion — firmware

Flight controller and gripper firmware for the [Hyperion](https://github.com/AmanTugolbekov/Hyperion)
smart drone.

> **Status: not started.** This repository currently holds the design the
> firmware has to satisfy, not an implementation. It is published early because
> the interface it must honour is already fixed and tested — see below.

---

## What this has to do

The aircraft side of a system whose other half already exists and flies. The
[ground station](https://github.com/AmanTugolbekov/Hyperion_drone_controller_app)
is written, verified against real hardware, and will not need changing: if this
firmware honours the agreed protocol, the existing app flies it unchanged.

Four jobs:

1. **Hold the link.** Accept control frames over Wi-Fi at 25 Hz and cut the
   motors if they stop arriving.
2. **Fly.** Turn stick values into motor commands, holding altitude so the
   pilot's throttle means climb and descend rather than raw power.
3. **Grip.** Drive the gripper servo on command — open, close, and report back
   whether something is actually held. **The commands for this are not designed
   yet, and they do not fit where the protocol originally said they would:**
   the Legacy flags byte has no room left. See §3.4 and §10 of the protocol
   document; that decision has to be made before this part can be written.
4. **Report.** Send battery and altitude, in the long-reply layout of §8.1 —
   the one the ground station already parses, so telemetry starts working the
   day the firmware sends it, with no change to the app. The reference board
   sends a five-byte reply with neither, which is why the app shows no battery
   indicator today.

## The interface

**[Hyperion/docs/PROTOCOL.md](https://github.com/AmanTugolbekov/Hyperion/blob/main/docs/PROTOCOL.md),
protocol version 1.0.** That document is the contract; this repository does not
restate the frame format, deliberately. A byte layout copied into a second file
is a byte layout that will disagree with the first one eventually, and the
disagreement will be discovered in the air.

What this firmware must implement is the **Legacy dialect** — §2.1 for the
frame, §3.1 for its flag bits, §6 for the timings. The GL and WIFI_8K dialects
in that document exist only because donor hardware varies; no Hyperion aircraft
will speak them.

Four requirements that are easy to miss and break everything:

- **The control stream is a dead-man switch.** No valid frame for 500 ms and
  the aircraft stops trusting the last sticks and starts descending; 3 s and it
  cuts the motors. Two stages, because cutting the motors on a half-second
  radio glitch turns a glitch into a crash, and never cutting them turns a
  dropped link into a fly-away. Safety properties, not conveniences.
- **Commands arrive repeated.** A flag such as take-off rides on ten
  consecutive frames because single packets are lost routinely. Act once — and
  note that edge detection alone cannot tell ten repeats of one press from two
  presses. The rule is in §6.2: a set bit is a new command only after it has
  been clear for three frames.
- **Emergency stop must bypass every queue.** It cuts the motors immediately,
  which means the aircraft falls — correct behaviour, and the reason it is the
  only red control in the app.
- **An invalid frame is discarded, not repaired, and does not refresh the
  failsafe timer.** Wrong length, wrong envelope, bad checksum, or any axis
  byte of 0: drop it.

### Acceptance

Before this firmware is flown it must pass the protocol's test vectors —
[`reference/vectors.json`](https://github.com/AmanTugolbekov/Hyperion/tree/main/reference)
in the umbrella repository, generated from the reference codec there. The
ground station already passes them. Two implementations that both pass agree
with each other by construction, which is the only reason anyone can say "if
this firmware honours the protocol, the existing app flies it unchanged" and
mean something checkable by it.

The vectors cover frame encoding, the per-dialect flag tables, the rejection
cases above, and the repeat-release rule. They do not cover flight: that is
what the airframe is for.

## Planned layout

```
src/
├── link/        Wi-Fi socket, frame parsing, checksum, failsafe timer
├── flight/      attitude loop, altitude hold, motor mixing
├── gripper/     servo control, grip detection
├── telemetry/   battery, altitude (protocol §8.1)
└── main.c
docs/
```

## Hardware target

Not yet chosen. The decision is coupled to the
[airframe](https://github.com/AmanTugolbekov/Hyperion_drone_hardware) and to
whether an existing flight stack is adapted or the control loop is written from
scratch.

Candidates under consideration: an ESP32 for its integrated Wi-Fi, or an STM32
paired with a separate Wi-Fi module for more headroom in the control loop.

## Contributing

The protocol document is the thing to read first. It records not only what the
wire format is, but how it was established and which two platform behaviours
make a correct implementation look broken.

Read it as a contract with a version number. If something in it has to change
for this firmware to be implementable, change it *there* — bump the version,
regenerate the vectors, note it in the changelog — rather than working around
it here. A firmware that quietly disagrees with the document is a firmware the
ground station will stop flying without anyone knowing why.
