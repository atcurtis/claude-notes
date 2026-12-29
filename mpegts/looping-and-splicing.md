# MPEG-TS: what goes wrong when looping or splicing

Lessons from re-timing streams so that a file can loop, or one stream can
follow another, without a break. **Observed** by measuring real files unless a
point says otherwise. See also [pcr-elapsed-time.md](pcr-elapsed-time.md).

## Timing

- **Carry one timeline across the loop for all programmes.** Their last PCRs
  fall at different times. When each programme's clock was carried on
  separately, a 4-programme file drifted apart by about 67 ms on every loop,
  without limit.
- **Leave room for the last frame.** Carrying on one PCR interval after the
  last PCR left video gaps of 33–100 ms per loop. Use whichever is later: that,
  or the last frame's timestamp plus one frame, less the new first frame's
  lead over its PCR.
- **Find the end of AAC audio by counting frames.** Count the ADTS frames in
  the last PES packet: each is normally 1024 samples at the header's sample
  rate. The gap between the previous PES packets is wrong when their sizes
  vary.
- **Audio merged in from another source must be re-timed** to the programme's
  own PCR. A programme has only one, named in its PMT.

## Packets

- **The continuity counter doesn't advance for packets with no payload**
  (**documented** in
  [Wikipedia's summary](https://en.wikipedia.org/wiki/MPEG_transport_stream)
  of the standard). So you can drop a PID's payload and keep its PCRs, in
  packets with only an adaptation field.
- **Look far enough ahead when splicing.** You need the first packet of every
  stream after the splice point. In one file a sparse audio stream's came 694
  packets later. Looking 1,000 packets ahead still left gaps there; 16,384
  didn't.

## Checking the result

**Don't rely on watching it.** A player such as VLC normally shows only the
first programme, so faults in the others go unseen. Measure PTS minus PCR for
each PID, and look for steps at the join.
