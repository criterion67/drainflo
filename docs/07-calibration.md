# 07 Calibration

The dose is a number of seconds, not a measured volume. You have to find out how many seconds your pump takes to deliver one cup.

**Do this on a bench with water, over a sink. Not in the attic with vinegar.**

## Setup

Inlet tube into a bowl of water, outlet tube into a container. Fill the bowl generously, at least a quart, so the pump cannot suck it dry and start pulling air part way through the run.

## Prime first

Run the pump until water flows steadily out of the outlet, then stop and empty the container.

If you skip this, the priming time gets baked into your number and every real dose comes out short.

## Measure

Two methods. The second is easier to do accurately.

**Method A.** Mark one cup on your collection container first: measure a cup of water, pour it in, mark the line, empty it. Then run the pump and time how long it takes to reach the line.

**Method B.** Run for exactly 60 seconds, then pour what you collected into a measuring cup and read it. Scale from there. If you got 80 mL in a minute, a cup takes about 178 seconds.

One US cup is 237 mL.

## Set the dose time

Add about 5 seconds of margin to whatever you measured. Slightly overdosing is harmless; underdosing defeats the purpose.

The reference build measured **105 seconds per cup**, roughly 135 mL/min, and uses a **110 second** dose.

The dose sequence lives in `script.drainflo_run_dose`, and that script reads `input_number.drainflo_dose_seconds` for the run time, so that helper is the single place the calibration number exists. The scheduled dose and a manual run both call the script, and so does anything else you point at it, such as the NFC tag on the vinegar bottle in the reference build. Setting the helper once, from the Home Assistant UI, covers all of them; you do not edit the script itself.

The script holds two delays. The first is a fixed 5 second settle after turn on, which exists so the relay has time to report its state back for verification; leave it alone. The second is the run delay, driven by `input_number.drainflo_dose_seconds`, and that is your calibration. For a 110 second total dose, set the helper to 105 (its default). If your dose time is different, change the helper's value, not the YAML.

## Re measure occasionally

Peristaltic tubing takes a set where the rollers compress it, and flow drops over time. Re run this test once a year.

**If a cup starts taking noticeably longer, that is your signal to replace the pump tube**, not just to increase the dose time.

## Heat, and why the re measurement matters more in a hot attic

What follows is one install's measurement in a Gulf Coast attic, not a general claim. Your attic will differ.

In the reference build an Aqara temperature sensor sits about 24 inches from the pump enclosure, so it reads attic air at the pump platform rather than up at the ridge. On 18 and 19 September 2026 it recorded daily peaks of 49.8C and 51.8C. The Kamoer NKP is rated 0 to 40C, so ambient at the pump runs roughly 10 to 12C over the rating every afternoon. September is not the worst of it; July and August are hotter.

Dosing at 05:00 is a deliberate response to that. Measured ambient at 05:00 was about 20C, well inside the rating, so the pump does its 110 seconds of work at the coolest hour of the day. The rating is exceeded at rest, not under load.

The expected cost of that heat soak is tube life rather than motor life. Silicone takes a set faster when it sits hot between runs, and a tube that has taken a set delivers less per second. So the annual re measurement above is not a formality in an install like this one. If a cup starts taking noticeably longer, replace the tube rather than raising the dose time.

Worth noting the relay's own temperature sensor is not a substitute for this measurement. The Shelly reports its internal chip temperature, which ran 27F above ambient at the afternoon peak and 38F above it at 05:00. The offset is not constant, so there is no single correction that turns it into an ambient reading.

## Vinegar versus water

Close enough. At 5 percent acetic acid the viscosity is near identical to water, so the number transfers.
