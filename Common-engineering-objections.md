# Why is there no ground plane?

Two reasons: to increase the sensitivity of the capacitive touch sensing, and because it wasn't clear what voltage I should use for a return plane. If I had more time and budget to experiment, I'd probably use one.

There's two big reasons to use a ground plane: to reduce [EMI](https://en.wikipedia.org/wiki/Electromagnetic_interference), and to remove crosstalk between adjacent signal lines. I didn't expect EMI to be a big problem, and it wasn't clear how to best use a ground plane (actually, a  signal return plane) to reduce crosstalk.

First, ground planes are tricky to get right with capacitive touch sensors, and can reduce sensitivity. I didn't have much time to experiment, so chose to skip the ground plane entirely. The high-current signals are pretty slow (the LEDs are modulated at 1 kHz cycles) and are slew-limited, so a ground plane doesn't really add a lot for EMI.

Second, it wasn't clear what the best voltage for the plane would be. Most of the high-frequency signals going around the board are the LED driver signals. The LEDs are have a constant 5V on the anode and are switched on the cathode side. This might imply that the appropriate current return plane might be a 5V plane, rather than ground. The only digital I/O signals are in a very localized section of the board (between the ATtiny84A and TLC5947) and have closely-coupled grounds, so don't form large return loop areas. This would argue for a 5V plane. But the 5V side is also the most noisy, so would cause the biggest problems with the capacitive touch lines. I didn't want to use a four-layer board because I wanted to keep prices down across multiple manufacturers.

I'd like to experiment more, but didn't have the time and budget to experiment with different PCB layout ideas for this revision.

# What's with all these electrolytic capacitors?

These add visual interest; they look better on the tree than an MLCC.

Some capacitance distributed over the 5V feed to the LEDs is good to keep the 5V line reasonably stable (see the [TLC5947 datasheet](http://www.ti.com/lit/ds/symlink/tlc5947.pdf#page=20), section 10), but I don't really care much about noise on the 5V line. The 5V lines only drives twinkling LEDs, which can handle some noise. The LDO can reject the noise from the 5V line to the 3.3V line.

However, to prevent electrolyte leakage during storage, I had to use polymer capacitors, which increase costs.  Polymer capacitors aren't widely available under 3.3µF, so scattering several around the 5V LED driver line drove up the input capacitance.

This increased the capacitance on the USB line to about 20µF, while the USB spec requires a maximum of 10µF. I simply crossed my fingers and hoped nobody would plug in a supply that would blow up at 20µF.

Using electrolytic capacitors also limited my choice of voltage regulators. Most LDO voltage regulators are very sensitive to the capacitance and ESR. (I avoided tantalum capacitors because somebody might hang this on a dead fir tree, so capacitors with a reputation for catching fire seemed like a bad idea.) A separate concern is that 
I also wanted the regulator to avoid catastrophic failure on a variety of failure modes, including USB supply failure (there's lots of lousy USB power supplies) and short circuit (liquid infiltration is likely on a bare-PCB decoration). This and a few other considerations limited me to only two LDOs (LT1129 and MCP1825S).

If I wanted to design this for mass production, I'd either skip the electrolytics altogether, or just use them for decoration and isolate them from the actual circuit.

# Why is the USB connector surface-mounted?

To let the board lie flat, and to save fab time.

This speaks to one of the expected failure modes: surface-mount cable connectors can often detach under stress, and sometimes delaminate the copper layer in the process. The connector I'm using is rated to 10,000 insert/remove cycles, but I doubt that's under the field conditions I expect: no outer case to guide insertion, users rushing to get all their Christmas decorations in place, blah blah blah.

One reason for using an SMT connector is that I want my users to be able to have flexibility in their choice of backstops. If they want to place it flat on a surface, or on a solid easel, an all-SMT design makes the back of the board nice and smooth.

The bigger reason is that my manufacturer [Macrofab](https://macrofab.com/) has 10-day turnarounds if certain conditions are met; one of these conditions is that there are no PTH components. I didn't think of this project until late in the year, and so wanted to be able to get several prototype revisions in before Christmas.

# How do you manage ESD?

I hope for a Christmas miracle.

In regions where Christmas is cold and dry, rubber shoes on a living room carpet can be a huge ESD producer. This can be transferred to the board through the capacitive touch sensors. This is particularly likely since the sensors are directly coupled to the user's finger (most capacitive sensors have a dielectric, such as glass, between the user's finger and the conductor).

Resistors R11-R16 are 50Ω resistors added as a fig leaf to ESD. The hope is that, in an ESD event, they will manage the current levels enough to let the microcontroller's built-in protection diodes handle it. Honestly, a TVS diode array would be better, but by the time I was working on this problem it was too late for me to make such a significant change.

# Why is it not battery-powered?

Alkaline batteries are short-lived, and rechargables are unsafe during both storage and use.

This circuit uses about 100mA typical (500mA max). This will drain a [typical AA battery pack](https://d2ei442zrkqy2u.cloudfront.net/wp-content/uploads/2016/03/QU1500_US_UL1.pdf) in a day or so. For continuous use for two weeks or so, an alkaline battery pack is clearly unsuitable.

Lithium-polymer batteries can [catastrophically fail](https://www.youtube.com/results?search_query=lipo+fail) if they are used outside of spec. If somebody leaves a LiPo battery connected in storage with other Christmas decorations, it could easily short against a metal decoration and catch fire. Also, if the bare PCB's power lines come into contact with a liquid spill or a metal decoration, it could result in an overcurrent situation and catch fire.

Another common Christmas decoration is a dead tree, and high-temperature conditions combined with dead trees is not a condition I want to risk with my close friends and family.