# Brake Input

The auto driver's brake is not equivalent to a human holding `S`. It applies full brake in a single physics step. A keyboard press ramps over roughly 333 ms.

The cause is that `input.event`'s third argument is the input filter, not a device index. Full proof, with engine source lines and rate constants, is in [docs/BRAKE_INPUT.md](https://github.com/ITakeCake/BrakeTestGUI/blob/master/docs/BRAKE_INPUT.md) in the repo.

This does not affect measurement correctness, since the 2 kHz figures are right for whatever input is applied. It does mean auto driver runs are not comparable to keyboard driven ones.

## Open question

The recorded curve shows brake ramping up, which looks like it contradicts the instant input finding. It probably does not, because input, torque and G are different quantities, but it is unverified. The channel to log to settle it is noted at the end of `docs/BRAKE_INPUT.md`.
