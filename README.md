# atari-antic

The Atari ANTIC display list processor, as a Rust crate you can use on its
own.

| Crate | Registry |
|---|---|
| [`emu198x-atari-antic`](https://github.com/emu198x/atari-antic/tree/main/crates/emu198x-atari-antic) | [crates.io](https://crates.io/crates/emu198x-atari-antic) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Atari 5200 and the 800XL use it.

## What it models

ANTIC reads a display list and the memory it points at, and hands GTIA the
picture data a line at a time. The crate covers:

- **Display list:** instruction fetch, jumps, blank lines and the interrupt
  bits, with the display list pointer and wrap behaviour.
- **Playfield:** character and bitmap modes, character set lookup, scrolling
  and the playfield width settings.
- **DMA:** which cycles of a line ANTIC takes, including memory refresh,
  player and missile fetches and the cut-off near the end of the line.
- **Registers and signals:** the $D400-$D40F registers, VCOUNT, WSYNC and
  the NMI status and enable bits.

The crate owns no bus. The machine steps it on the master clock and
supplies memory through the `AnticMemory` trait, so ANTIC sees memory as it
stands at the moment of each fetch.

It has an NTSC and a PAL region (262 and 312 lines a frame) and makes no
distinction between ANTIC silicon revisions. I have not checked whether
any revision behaves differently.

## Using it

```rust
use emu198x_atari_antic::{Antic, AnticRegion};

// A display list at $6000: one mode 2 text line with its screen data at $2000.
let mut ram = vec![0u8; 65536];
ram[0x6000..0x6003].copy_from_slice(&[0x42, 0x00, 0x20]);

let mut antic = Antic::new(AnticRegion::Ntsc);
antic.write(0x02, 0x00); // DLISTL
antic.write(0x03, 0x60); // DLISTH
antic.write(0x00, 0x22); // DMACTL: normal width, display list DMA on

let line = antic.process_line(&ram[..]);
println!("{} cycles stolen from the CPU", line.dma_cycles);
```

The [API documentation](https://docs.rs/emu198x-atari-antic) is on docs.rs.

## How it is checked

The tests are unit tests inside
[`lib.rs`](https://github.com/emu198x/atari-antic/blob/main/crates/emu198x-atari-antic/src/lib.rs).
They cover display list handling, every playfield mode, DMA cycle
positions, WSYNC, VCOUNT, NMI status and register reads. Their comments
name a source in only a few places:

| Area | Checked against |
|---|---|
| CHBASE write reaching the glyph fetch two cycles later; character set storage | *Altirra Hardware Reference Manual*, "Character set storage" |
| Playfield width changes in the middle of a line | *Altirra Hardware Reference Manual*, "Dynamic changes to playfield width" |
| Fixed DMA slots (missiles, display list, players) | *Altirra Hardware Reference Manual*, section 4.14 |
| Refresh pushed back to cycle 106 at the latest | "The manual", which the test comment does not name further |
| Everything else | No source is named in the tests |

Some behaviour in the code cites the source of other emulators (Altirra's
`antic.cpp` and atari800's `antic.c`) rather than a measurement, for example
the reads of unused registers. Those are implementations, not measurements
of hardware. No test here compares the crate with a recording from a real
Atari.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Aatari-antic),
where this chip's issues carry the `chip:atari-antic` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

- **Where the visible picture starts and ends.** The code marks scan lines 8
  and 248 as the visible range and describes the first as "approximate".
  It uses them to decide when vertical blank begins and ends.

No other uncertainty is recorded.

## Not modelled

- **The light pen.** PENH and PENV read as zero; the code marks both "not
  implemented".

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Atari model and its ANTIC revision, include
the display list or register sequence, and say what real hardware does and
how you know: a manual page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/atari-antic/blob/main/crates/emu198x-atari-antic/CHANGELOG.md). Releases go
through release-plz: merging its release pull request tags the crate and
publishes it.

Licensed GPL-2.0-or-later.
