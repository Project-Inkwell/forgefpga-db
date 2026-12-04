# Project Inkwell: Renesas ForgeFPGA

The device database of the Renesas ForgeFPGA SLG47910 for
[nextpnr](https://github.com/YosysHQ/nextpnr)'s himbaechel `slg47910` uarch and
its bitstream tools (Project-Inkwell/forgefpga-flow): its routing graph, logic sites and
pads, which kinds of switch-matrix hop the vendor's own router takes, its
timing, and the configuration image's format.

## Devices

| Device   | Sites                          |
| -------- | ------------------------------ |
| SLG47910 | 140 logic, 40 memory, 184 pads |

## Using it with nextpnr

The uarch builds its chipdb from this database through a configuration option:

    cmake . \
      -DARCH=himbaechel \
      -DHIMBAECHEL_UARCH=slg47910 \
      -DHIMBAECHEL_SLG47910_DB=/path/to/forgefpga-db

## Layout

    slg47910/graph.json
    slg47910/hops.json
    slg47910/timing.json
    slg47910/template.bin
    slg47910/axi_perm.bin
    slg47910/row_formulas.json
    slg47910/clock_w0.json

- **`graph.json`**: the routing graph. `grid`: the array's `width` and `height`
  (32 x 32). `wires`: each routing node's `id`, its `name` in its tile
  (`U0B3N0` is level 0, up, branch 3, index 0; `SP_L0_<sx>_<sy>_p<k>` the k-th
  pin of a site) and the tile's `x` and `y`. `pips`: each edge's `src` and `dst`
  node and its `cost`, the vendor's delay estimate in femtoseconds. `sites`:
  each site's `type` (`L0` logic, four slices of a LUT6 and a flip-flop; `L1`
  the memory view of an L0 site; `L6` a pad), its tile (`x`, `y`, `z`), its
  coordinates among sites of its kind (`sx`, `sy`) and its `pins`, each a
  `name`, the `node` it is and its `dir`.
- **`hops.json`**: every kind of hop between two switch-matrix muxes the vendor's
  router took, as `[mux, source, dx, dy, count]`: the mux driven and the mux it
  comes from, each as `[level, "U" or "D", branch, index]`, how far the source's
  tile is from the mux's, and how often it was taken. The uarch offers its
  router only these.
- **`timing.json`**: per speed grade, each pip's delay class, the way out of a
  logic site per port and wire, and the logic units' arcs.
- **`template.bin`**: the device's default configuration image (45,056 bytes),
  which every image starts from.
- **`axi_perm.bin`**: how a raw configuration image maps to the MCU/SPI format
  the Shrike loads (46,408 bytes).
- **`row_formulas.json`**: which bit each site-configuration signal is, per
  kind of unit row.
- **`clock_w0.json`**: the fixed bits a design clocked from W0 (the 50 MHz
  oscillator) needs.
