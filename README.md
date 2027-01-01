# Yahboom Gamepad for Wendoo

<img src="icons/stick.svg" alt="A gamepad with a micro:bit in its slot and its thumb stick enlarged" width="160">

Use a [Yahboom gamepad](https://www.yahboom.store/products/basicgamehandle)
with your [BBC micro:bit](https://microbit.org/buy/bbc-microbit-single/), and
program it in Wendoo. Drive a robot, control a game on the micro:bit's display, or make a remote for
anything else that listens over radio.

## What is this?

**[Wendoo](https://github.com/wendoo-lang/wendoo-lang)** is a programming
language made of tiles. You place tiles side by side to make rules, and each
rule reads like a sentence: WHEN something happens, DO something.

**The [BBC micro:bit](https://microbit.org/buy/bbc-microbit-single/)** is a pocket-sized computer with
buttons, lights, sensors and a radio.

**The [Yahboom gamepad](https://www.yahboom.store/products/basicgamehandle)**
is a game controller that a micro:bit plugs into. It has
a thumb stick and four colored buttons.

This library adds tiles for the gamepad to Wendoo, so your project can use
the stick and the buttons.

## What you need

- A [BBC micro:bit V2](https://microbit.org/buy/bbc-microbit-single/)
- The [Yahboom gamepad for micro:bit](https://www.yahboom.store/products/basicgamehandle),
  sold as the **Basic Game Handle**
- The [Wendoo micro:bit app](https://microbit.playwendoo.com), which runs in
  your web browser

To control a robot, you also need the robot and a second micro:bit for it.

## Getting started

1. Open the [Wendoo micro:bit app](https://microbit.playwendoo.com) and create a
   project.
2. Open **Libraries**, find **Yahboom Gamepad** and add it.
3. Try the new tiles, starting with the example below.
4. Send your program to the micro:bit, then plug the micro:bit into the gamepad.

This example shows a heart while you hold the red button:

```
WHEN [button] [red]   DO [draw image] [heart]
```

## The tiles

| | Tile | What it does |
| --- | --- | --- |
| <img src="icons/button.svg" alt="" width="48"> | **button** | Tells you when a colored button is held down. Add **red**, **green**, **blue** or **yellow** to choose which. |
| <img src="icons/stick.svg" alt="" width="48"> | **stick** | Tells you where the thumb stick is. Add **up**, **down**, **left** or **right** to react to one direction. |
| <img src="icons/pushed.svg" alt="" width="48"> | **pushed** | Goes after **stick**. It makes things happen only while the stick is pushed, in any direction. |
| <img src="icons/receive-stick-position.svg" alt="" width="48"> | **receive stick position** | Goes on the other micro:bit. It picks up the stick position that the gamepad sends over radio. Use it to control a robot. |
| <img src="icons/decoded-stick-position.svg" alt="" width="48"> | **decoded stick position** | For advanced projects that handle radio messages themselves. Use it to build your own radio remote. |

Each tile has its own help page in the app, with examples.

## Drive a robot

With two micro:bits, the gamepad becomes a remote control. This example drives
a Cutebot, a small robot car.

**On the gamepad**, send the stick position all the time:

```
WHEN [ ]   DO [radio send] [stick]
```

**On the robot**, add the **Cutebot** library as well as this one. Then drive
wherever the stick points:

```
WHEN [receive stick position]   DO [cutebot drive]
```

Push the stick and the robot goes that way. Let go and it stops.

Both micro:bits need to be on the same radio group. If other people nearby are
using radio too, choose a group number of your own with the **set radio group**
tile on both.

## More ideas

- Show an arrow on the display for the direction of the stick.
- Play a different sound for each colored button.
- Make a ski game on the display. You are one dot at the bottom, and gates slide
  down toward you. Steer through the gaps with the stick.
- Use the red button as an emergency stop for your robot.
