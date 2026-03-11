<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a multi-layer parallax VGA generator. It creates a dynamic visual effect where five distinct graphical layers move across the screen at different speeds, creating an illusion of depth.

The animated movement is driven by an internal 10-bit counter that increments every frame (triggered by the vsync signal). Each layer's position is calculated using different bit-shifts and multipliers of this counter to achieve the parallax effect.

The patterns are generated using XOR-based checkerboard logic applied to the pixel coordinates (X and Y).

Layers A, B, and E utilize spatial dithering (alternating pixels) to simulate transparency, allowing the background layers to show through.

The base color of the scene is determined by the ui_in pins. The design automatically calculates complementary and darker shades for the distant layers to enhance the 3D effect.


## How to test

Once the design is loaded and a VGA monitor is connected via a TinyVGA PMOD:

Set the Clock: Provide a standard VGA clock of 25.175 MHz to the clk pin.

Reset: Pull the rst_n pin Low momentarily to initialize the internal frame counter, then release it (High).

Adjust Colors: Use the input dip switches (ui_in[5:0]) to change the color scheme.

ui[1:0] controls Blue bits.

ui[3:2] controls Green bits.

ui[5:4] controls Red bits.

Note: The logic is inverted (~), so turning a switch OFF (0) will result in a brighter color component for that channel.

Observe: You should see five layers of checkerboard patterns moving at varying speeds.


## External hardware

TinyVGA PMOD: Required to convert the digital uo_out signals into the analog signals and resistor-ladder voltages needed for a VGA monitor.

VGA Monitor: Capable of displaying a standard 640 * 480 @ 60Hz signal.

Input Switches: (Optional) To interactively change the color palette of the animation.

