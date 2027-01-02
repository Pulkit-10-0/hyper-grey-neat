# Hyper Grey • Zero-suppressed motion hold

**Team** — Pulkit Kapur, Prakhar Chandra and Harshada Nayyar

A single decoder converts incoming spikes on 96 electrodes into two velocity estimates every 4 ms. The same circuit handles all three recordings. The design uses a 200 ns clock and requests 30% utilization.

## What changed

The starting point is [salman_rks at c7ab512](https://github.com/MMSalman26/salman-rks-neat-decoder/tree/c7ab512bdc6a0479e77de87db56110fad81a5f48), licensed under Apache-2.0. We retain its learned filters, sparse feedforward and recurrent networks, serial layer engine, offline training recipe, unit ordering and per-axis calibration. We changed the inference schedule, the output circuit, the loaded control word, the integer reference and the image generator. Our question was whether the chip can avoid some feedforward work without slowing down the recurrent state.

1. **Keep the recurrent updates.** The input filters advance every bin. A nominal main update occurs when the input event count reaches the configured threshold. A second count decides whether this update also advances the recurrent state. Both counters consume the same input packets as the original engine.
2. **Skip main-only work during quiet motion.** At every recurrent update, compare the combined X and Y codes before smoothing with a symmetric half-open interval `[-L, L)`. If both are inside, hold the prediction across any intervening main-only update. Always execute the next recurrent update and reassess the condition. This preserves the recurrent schedule even during a pause. The skipped update still consumes its nominal event packet.
3. **Correct the held value.** Holding a stale prediction through a change of direction can hurt accuracy. A short causal filter tracks the recent raw output. At an actual neural update we latch the difference between the new value and this filtered estimate. We use that difference to adjust the prediction over the short gap between updates. A second slow filter attenuates output bias. The arithmetic runs at the end of a bin, isolated from the serial engine's intermediate sums.

The only interval used by the correction is the saturating distance to the latest actual neural refresh, from zero through seven bins. It resets on each refresh. It does not control the compute schedule. There is no absolute time input or measurement-window detector. The same equations apply on every bin.

## Changes since the previous Hyper Grey release

This revision keeps the same training, loaded weights, arithmetic precision, refresh schedule and output latency as [Hyper Grey's earlier release](https://github.com/Pulkit-10-0/hyper-grey-neat/tree/fa8b4df5e7f17079b62d8f3c43c0d7bea824c54e).

* For each weight bit, the generator groups up to four matching rows. Each group tests its operand magnitude before driving the rest of the selection tree. An input of zero keeps the entire column quiet even when the address advances. The local copies of each enable drive at most ten such groups each.
* Each nonzero weight is a signed power of two. The sign of the input selects which weight bit goes to the positive or negative sum before the magnitude is shifted. Only one side can select a nonzero product. The sum trees keep the same widths and the same addition order.
* One row decoder selects weights for both arithmetic trees. Each reduction group covers four input lanes. The older implementation used eight copies of the decoder and two lanes per group.
* The final X and Y adders receive the partial sums only when the engine has finished. Earlier changes to the partial sums stay inside the engine.

The shared decoder may need longer wires and additional buffers after placement. Routed power, setup timing and hold timing remain unverified.

## Integer implementation

The front end maps the electrode events to 96 columns. Single and cascaded leaks and rotating filters produce 120 signed features. The main branch uses 160 and 64 ReLU units. A 96-unit projection feeds 96 gated recurrent units. The fixed-weight matrices are shared. Read-in adjustments, filter means, readout weights and control parameters are loaded per recording. The new threshold occupies bits 15 through 12 of image word 4096, in units of 256 raw codes.

| Recording | Main events | Recurrent events | Smoothing shift k | Quiet limit L |
|---|---:|---:|---:|---:|
| 2016-06-22 | 20 | 28 | 1 | 1536 |
| 2016-06-30 | 10 | 20 | 0 | 768 |
| 2017-01-31 | 6 | 16 | 0 | 1536 |

For each axis, let `r` be the current raw neural code, held between actual updates. The following operations are ordered, with signed arithmetic right shifts. All states start at zero.

```text
recent = recent - (recent >> 3) + r
base   = base   - (base   >> k) + r
drift  = drift  - (drift >> 11) + base
if refreshed:
    trend = (r - (recent >> 3)) << k
    age = 0
else:
    age = min(age + 1, 7)
output = base + (((age - 1) * trend + 8) >> 4) - (drift >> 13)
```

The two axes use the same logic. A final clock cycle isolates the correction from the engine. The affine map stored in `submission.json` converts output codes to velocity as specified by NEAT.

## Offline training and generation

The CPU pipeline learns the shared projection and filter bank across the three masked recordings. It fits the main network and a first recurrent network, trains the final recurrent network behind the first one's projection, rounds readouts using feature covariance and orders the units to reduce transitions. Training includes random electrode gains, dropout, noisy filter features, recency sampling and targets spanning the output hold intervals. Straight-through rounding moves the weights onto the hardware grid. Auxiliary training targets require no inference logic.

The training inputs are the labeled training and validation prefixes. The public test was used to compare discrete configuration choices, including the quiet thresholds, phase and drift settings. The upstream authors also selected seeds and settings using public scores. A small public-score difference can disappear on retraining. The test labels are unnecessary for either training or generation.

From the repository root, with NEAT's NumPy and PyTorch environment, run

```sh
bash pipeline/run_pipeline.sh train /path/to/organizer-masked-data
bash pipeline/run_pipeline.sh generate indy_20160622_01
bash pipeline/run_pipeline.sh generate indy_20160630_01
bash pipeline/run_pipeline.sh generate indy_20170131_02
```

The training step creates its own `models/` directory. Each generation step writes the recording's image and common headers under `rtl/gen/` and updates its output calibration. No downloaded or pre-existing model is required. The optional scoring tool is separate from training and generation.

## Local checks and lessons

Simply spacing out all neural updates degraded accuracy. Keeping the state updates and skipping selected feedforward passes gave a better trade-off. The causal correction addresses the gap between held outputs. In a matched behavioral simulation of the first 5,000 public test bins per recording, main runs fell from 6,026 to 4,243. Recurrent runs stayed at 2,943. The serial engine received 16.1% fewer active clock edges. These counts omit physical capacitance, clock distribution, leakage and the cost of the new arithmetic. Only routed evaluation can establish power.

| Recording | X R² | Y R² | Mean R² |
|---|---:|---:|---:|
| 2016-06-22 | 0.860678 | 0.843102 | 0.851890 |
| 2016-06-30 | 0.663860 | 0.810384 | 0.737122 |
| 2017-01-31 | 0.839184 | 0.820255 | 0.829720 |
| **Equal-weight mean** | | | **0.806244** |

These are local results after regenerating the new images from the published upstream training checkpoint. The behavioral Verilator replay matched the independent integer outputs across 292,305 test bins. The maximum latency from tick to output was 131.8 µs. NEAT's independent training, place and route, timing and power checks determine the official result.

## Attribution

The source and weights underlying the local comparison come from [MMSalman26's decoder](https://github.com/MMSalman26/salman-rks-neat-decoder/tree/c7ab512bdc6a0479e77de87db56110fad81a5f48). The changes described above are by Hyper Grey. The inherited and modified files are distributed under [Apache-2.0](LICENSE).
