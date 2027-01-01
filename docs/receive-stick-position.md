```brain noframe when
{ "tile": "${tileId}" }
```

# Receive stick position

Receives the stick position another micro:bit sends over radio.

---

Use it to drive a robot from the gamepad. On the gamepad, send `stick position`
with `radio send`. On the robot, put this tile on the WHEN side and
`cutebot steer` on the DO side, with nothing after it: the robot goes where the
stick points.

The rule runs each time a position arrives, and a centered stick counts, so
letting go of the stick stops the robot. Other radio messages are ignored. Both
micro:bits must be on the same radio group.

```assistant
The canonical remote-control brain is one rule: WHEN "receive stick position" DO "cutebot steer" with its slot empty; steer takes the position from the WHEN result. Prefer this over "radio receive buffer" with "decoded stick position". The sender runs DO "radio send" "stick position". It is an event, not a level: it fires only on a think when a position packet arrived, and a centered (0, 0) packet fires too. When several packets are waiting it gives the newest and drops the older ones. Text, numbers, and foreign packets never fire it. It goes only at the head of a WHEN.
```
