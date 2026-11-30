# Bardo states

An interactive tour of the Bardo states. The clock, the curves and the mantra syllables are Plain Ada, compiled to WebAssembly. The page draws, and nothing else.

**Open the tour:** https://rawcdn.githack.com/RobertBoettcherSF/bardo-visualization/52f2d85355a66a3fb2b75d1c3f1ea5ffef2887d3/index.html

The tour is in UK English. Other languages can be overlaid later. The book’s own order is the default: it starts at the primary Clear Light, the moment of death, and runs forward to rebirth. Jung’s reverse order is the other choice on the order toggle, and the page remembers that choice. His three commentary screens stay in the code. In book order they are left off Next and Previous and open from Menu, under “Jung’s commentary”. In Jung’s order they still come first. The interval curves are hidden until Menu switches them on. Follow moves toward liberation and Don’t follow moves toward rebirth, in either order. The day scrubber jumps to the screen for that day. A life starts at the primary Clear Light in book order and at the womb in Jung’s order. A coda follows every ending and returns to the opening.

Every screen has an ID such as `J20-B00`; the list is in [docs/SCREEN-IDS.md](docs/SCREEN-IDS.md).

## Build

The build uses the shared AdaWebPack at `$ADAWEBPACK` or `~/toolchains/adawebpack-24`. It stops if that directory is missing. It does not download a toolchain. `tools/get-toolchain.sh` is opt-in and installs there only after you agree to the download.

```sh
./build.sh
```

`build.sh` writes `index.html` and `version.txt`. The stamp is `v0.1 bYYYYMMDD-HHMM <sha>` in Europe/Berlin, with a trailing `+` if the tree was dirty. The same string is on the page.

## Test

```sh
./run-tests.sh
```

That compiles `tests/smoke.gpr` with `-gnat2022 -gnata -gnatwa -gnatwe` (warnings fail the build), checks that `libgnat` is not dynamically linked, runs the smoke, and runs `node tests/graphemes.mjs`.

The browser smoke needs Chrome and `puppeteer-core`:

```sh
npm install
node tests/browser/smoke.mjs
```

## Page

Open `index.html`. The font is the sibling file `assets/devanagari-subset.woff2`. Wasm is instantiated from the bytes embedded in the page.

The MIT licence covers this code. The words on the page are ours, checked against the Evans-Wentz book (public domain) and a private German working text that is not in this repository.
