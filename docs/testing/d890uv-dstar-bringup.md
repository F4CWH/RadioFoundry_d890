<!-- SPDX-License-Identifier: MIT -->
<!-- Copyright (c) 2026 The RadioFoundry Authors -->

# AT-D890UV D-STAR bring-up plan

What it would take to run D-STAR DV on the AT-D890UV (`boards/d890uv`), the order to try it in, what each stage
proves, and the knob in the source to change when it doesn't. The feature itself is the shared D-STAR stack
(`core/dstar`, `core/radio/radio_dstar.c`); its spec is `docs/spec/dstar.md`. Nothing here is a D-STAR feature of the
radio's own: D-STAR reaches a board only through the air interface ([air-interface.md](../spec/air-interface.md)), as
P25, NXDN and YSF do, so the work is to confirm the d890's existing air path carries the profile, not to write
D-STAR code for the radio.

The radio is an AnyTone AT-D890UV (and its rebrands; the survey entry is in [radios.md](../spec/radios.md)). The
board family, MCU and baseband are in [hardware-anytone.md](../spec/hardware-anytone.md); the SCT packet modem is in
[modem-sct.md](../spec/modem-sct.md). Which radios could carry D-STAR is
[feature-matrix.md](../feature-matrix.md). The build switch is `CONFIG_DSTAR` ([build-config.md](../build-config.md)).

## Status

**Blocked: not yet buildable on this radio.** The D-STAR stack and the d890 board live on two upstream branches
(`feature/dstar-integration` and `radio/d890uv-bringup`) that branched from a common commit about a year ago and
never reconverged. Neither tree holds both, and a local merge brings a year of unrelated changes with it. The clean
fix is upstream merging the two onto a common main; this plan is the d890 side, ready for when it builds. Until then
every stage below is untried on this radio.

## 1. How D-STAR reaches the d890

The d890 has no air code of its own. P25, NXDN and YSF already run on it through the shared soft modem on a sample
tap (`board.air = &air_tap`, `boards/d890uv/tap_d890uv.c`): the receiver reads the discriminator on an ADC pin (PC0),
the transmitter writes a deviation-calibrated PWM (PB9), and `air_tap` hands both to `core/air/air_softmodem.c`.
D-STAR adds one more air profile (`dstar_air_mode`) over that same path, so the radio needs no new driver.

`air_tap`'s fit for any profile is whatever the soft modem reports against the d890's baseband
(`air_softmodem_rx_fit` / `air_softmodem_tx_fit` on `d890uv_baseband`, `air_tap.c` `fit()`). So whether the d890
offers D-STAR is decided generically: if the soft modem accepts the D-STAR profile at the d890's tap sample rates and
transmit shaping, `dstar_engine_fit` is non-zero and `radio_dstar_fits` is true, and the D-STAR mode is offered where
the frequency allows a digital mode. No per-board list, no per-board calibration.

Voice is the d890's other shared path. The radio has no MCU PCM path (`BOARD_NO_PCM`); the SCT baseband carries the
microphone's PCM to the voice codec and plays the codec's blocks on the speaker (`BOARD_MODEM_PCM`,
[modem-sct.md](../spec/modem-sct.md) 7.3). That is the path P25 voice uses today. D-STAR's 2400 bit/s MBE codec
([mbe-2400.md](../spec/mbe-2400.md)) runs on the same path (`imbeVoiceBegin2400`), so if P25 voice plays on the
radio, D-STAR voice has a proven home.

## 2. Feasibility: the three things to confirm

| # | Crux | What is known | To confirm on the radio |
|---|---|---|---|
| A | Receive: GMSK 4800 bit/s, 2-level, demodulated on the PC0 tap | The tap already carries P25 C4FM at 4800 sym/s, so the sample rate (`TAP_HZ`) and bandwidth suit 4800 symbols. The soft modem gained D-STAR's GMSK on the feature branch | That `air_softmodem_rx_fit` returns `AIR_FIT_RX` for the D-STAR profile at `TAP_HZ`, and that the tap equalizer (`tap_read` in `tap_d890uv.c`) does not spoil a 2-level signal. The equalizer is tuned for the 4-level modes; a D-STAR receive may want it checked |
| B | Transmit: the Gaussian pulse (BT 0.5) at ±1200 Hz deviation as PWM on PB9 | The tap transmitter is deviation-calibrated (`TX_COUNTS_PER_KHZ`), so it renders an arbitrary shape, not a fixed chip filter. The Gaussian pulse table is built with `CONFIG_DSTAR` | That `air_softmodem_tx_fit` returns `AIR_FIT_TX` (full, not `AIR_FIT_SHAPE_APPROX`, which is for a chip whose own pulse filter is fixed), and that the bench decodes the radio's transmission |
| C | Voice memory: the 2400 bit/s MBE codec on the `BOARD_MODEM_PCM` path | The d890 has no vocoder to lend MCU RAM (`HAL_VOCODER_LEND_BYTES` is not defined); it uses the modem-PCM path, the `RADIO_AIR_DV_OWN` arrangement in `docs/spec/dstar.md` 5.4. P25 voice already uses it | That the 2400 codec (`CONFIG_IMBE`, built without the full-rate codec where D-STAR is its only user) fits the d890's codec task alongside what runs there, and that a decoded D-STAR call plays |

If A and C hold the radio can receive and hear D-STAR; B adds transmit. A radio that reports `AIR_FIT_RX` only still
offers D-STAR, receive-only, and PTT is refused with `TXDENY_AIR_NO_TX` (`docs/spec/dstar.md` 5.2).

## 3. Build

Once D-STAR and the d890 board are on one tree:

```
make BOARD=d890uv CONFIG_DSTAR=y
```

`CONFIG_DSTAR` also builds the air interface and the voice codec. Expect flash and RAM growth; compare the PR's CI
sizes with `main` as [contributing.md](../dev/contributing.md) asks. If the d890's provider cannot carry the profile
at all, the board builds D-STAR off as not written (`BOARD_NOT_WRITTEN += DSTAR` in `boards/d890uv/config.mk`), not
`BOARD_UNSUPPORTED`: the hardware can do it, the path just is not confirmed.

## 4. The checklist

The bench is remote: every check reads the debug link (`tools/rfoundry_debug.py`) or the SDR bench. The D-STAR view
sections (`dstar`, `dstar_rx`) and `DL_CMD_DSTAR` carry everything the HIL needs
([debuglink.md](../spec/debuglink.md); `docs/spec/dstar.md` 5.6-5.7). Add the feature to
[tests/hil/features.toml](../../tests/hil/features.toml) (`dstar`) and mark the HIL tests
`@pytest.mark.feature("dstar")`. Nothing transmits without `--allow-rf`.

| Stage | Proves | Reads | Knob on failure |
|---|---|---|---|
| 1. Fit | The provider carries the profile | `dstar.fit` over the debug link, or `radio_dstar_fits` in a view key | `air_softmodem_rx_fit` / `tx_fit`, the baseband rates in `tap_d890uv.c` (`TAP_HZ`, `TX_HZ`, `TX_COUNTS_PER_KHZ`) |
| 2. Mode switch | The engine starts and stops with a D-STAR channel | `dstar.flags` shows `RADIO_DSTAR_ON` on the channel, clear off it | `radio_sm.c` mode gating; the frequency must allow a digital mode |
| 3. Receive from the bench | A header, a late entry and an inverted signal are each heard with their fields | `dstar_rx` counters (`headers`, `late_entries`, `syncs`), `radio_dstar_heard` (`my`, `ur`, `rpt1/2`, `msg`) | crux A: the tap equalizer, the soft modem's sync thresholds |
| 4. Voice | A decoded call plays | `dstar.flags` `PLAYED`; listen on the bench or the speaker | crux C: codec memory, `imbeVoiceBegin2400`; `RADIO_DSTAR_NO_VOICE` means no memory for the codec |
| 5. Callsign, UR | PTT is refused without a callsign; every UR form of `docs/spec/dstar.md` 6 shows in what PTT sends | `radio_dstar_sends`; a codeplug write sets MY (`--callsign`); `DL_CMD_DSTAR` sets UR | the D-STAR codeplug record; `RADIO_DSTAR_NO_CALL` |
| 6. Transmit off air (`--allow-rf`, `--dstar-mhz`) | The bench decodes the radio calling CQ and the echo command | `tools/bench/dstartool.py decode` | crux B: `TX_COUNTS_PER_KHZ`, the Gaussian pulse, `TX_SETTLE_MS` |

Record the run with `tools/bringup.py run --radio d890uv` ([tests/hil/README.md](../../tests/hil/README.md)), and note
each stage as passed or untested in the PR, never as a config claim the radio has not earned
([build-config.md](../build-config.md)).

## 5. Open items

- The soft modem's D-STAR fit and the Gaussian pulse come from the feature branch; they are not on this branch yet
  (see Status).
- The tap equalizer (`tap_read`) is tuned for the 4-level modes. A first D-STAR receive on the radio should compare
  `headers` against `headers_bad` with the equalizer in and out.
- No D-STAR entry exists yet in `boards/d890uv/config.mk` or `tests/hil/features.toml`; add them with the first build.
- The SCT baseband runs DMR and its own AMBE+2 vocoder; D-STAR runs while the DMR stack is stopped, as P25 does, so
  check stage 4 does not contend with a running DMR slot.
