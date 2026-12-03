# ur-elrs-joy

A radio transmitter as the car's joystick: an **ExpressLRS (ELRS) receiver** on a USB-TTL adapter →
`sensor_msgs/Joy` in the Xbox layout the racing stack expects (ROS 2, Python). Written by HyungJun Kim
(@Brojoon-10) for UNICORN Racing. MIT license.

Why: an ELRS link reaches much farther than a Bluetooth/2.4 GHz gamepad and has a failsafe, which matters when the
joystick's deadman button is the first way to stop the car.

## What it does

- Reads CRSF frames from the receiver (FT232RL at 420 000 baud, `/dev/ELRS_FT232`; CP2102 at `/dev/ELRS` also
  supported) and publishes `Joy` at 100 Hz (8 axes, 11 buttons).
- **CRSF CRC-8 check on** (polynomial 0xD5): frames corrupted by connector noise or vibration are dropped; channel
  range check as a second line. `enable_crc:=false` for adapters that cannot run 420 000 baud exactly.
- **Safety:** settling window at start, failsafe after 0.5 s without signal, a 3-position LB switch with debouncing,
  A-button debouncing, and a guard on RB (the autodrive / deadman button) against phantom presses.
- Debug: raw channels and JSON statistics (`/elrs_joy_node/debug_stats`).

Mapping (launch defaults): throttle `axes[1]` = CH2, steering `axes[3]` = CH0 (inverted), A = CH7, LB = CH5,
RB = CH6; per-axis calibration (min, mid, max) in `launch/elrs_joy.launch.xml`.

## Install and run

### With an agent

```text
Clone https://github.com/unicorn-racing/ur-elrs-joy into a ROS 2 (Jazzy or Humble) workspace, read README.md, install
the udev rule, build and launch it following "Install and run -> By hand", and show me /joy while I move the sticks.
Ask before using sudo.
```

The agent installs the udev rule (sudo), builds the package and checks that `/joy` changes with the transmitter.

### By hand

```bash
sudo udev/udev_rules_elrs.sh          # /dev/ELRS_FT232 (FT232RL) and /dev/ELRS (CP2102)
colcon build --packages-select elrs_joy
ros2 launch elrs_joy elrs_joy.launch.xml
```

Builds on ROS 2 Jazzy and Humble (checked 2026-12-03). Needs `python3-serial` (rosdep installs it).

History: from `sensor/elrs_joy` of [HMCL-UNIST/unicorn-racing-stack](https://github.com/HMCL-UNIST/unicorn-racing-stack).
