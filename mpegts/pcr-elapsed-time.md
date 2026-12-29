# MPEG-TS: turning PCRs into elapsed time

The format is defined in ISO/IEC 13818-1, also published as ITU-T H.222.0. The
facts marked **documented** were checked against
[Wikipedia's summary](https://en.wikipedia.org/wiki/MPEG_transport_stream), not
the standard itself.

- **A PCR counts a 27 MHz clock:** `base × 300 + extension`, where the base has
  33 bits (90 kHz) and the extension 9 bits (0–299). **Documented.**
  Milliseconds = ticks / 27000.
- **It wraps every 2³³ / 90000 seconds, about 26.5 hours.** Subtract modulo
  `2³³ × 300`, or a long-running stream will jump back a day.
- **It rarely starts at 0.** Measure from the first PCR you see.
- **A PCR should come at least every 100 ms.** **Documented.**

## When the clock jumps

- **A packet with `discontinuity_indicator` set can start a new clock**
  (**documented**). Keep the time elapsed so far, and measure on from the new
  PCR.
- **Badly made streams jump without setting it,** for example when a file is
  looped. A normal wrap also looks like a backwards jump, so don't treat every
  one as a new clock. Take the difference modulo the wrap:
  - small (say, under a second): normal, whether or not it wrapped;
  - large: a jump, so treat it as a new clock.

  This rule is **inferred**; choose the limit to suit your streams.
- **Keep one clock per programme.** Each programme names its PCR's PID in its
  PMT, and different programmes' clocks are unrelated.
