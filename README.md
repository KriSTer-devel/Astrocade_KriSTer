# Bally Astrocade for KriSTer (AMD Kria KV260)

KV260 port of **Bally Astrocade** (`astrocade`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Console
- **Status:** **PORTED + VERILATOR SV-LINT PASS (pending morning Vivado .bit.bin & KV260 HDMI test)**
- **Port Notes:** Fixed ADC_BUS inout; PLL 14.318MHz (0.004% err).
- **Live HDMI Test:** Pending morning KV260 hardware validation with real game ROMs *(no ROMs or BIOS files are included in this repository)*

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/Astrocade_MiSTer](https://github.com/MiSTer-devel/Astrocade_MiSTer)
- **Upstream Commit:** `5173e5078933`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_astrocade_kv260.tcl`), drop-in core manifest (`astrocade.kvcore`), and `manifest.json`

## Building

```bash
git clone https://github.com/KriSTer-devel/Template_KriSTer.git
git clone https://github.com/KriSTer-devel/Astrocade_KriSTer.git
git clone https://github.com/MiSTer-devel/Astrocade_MiSTer.git Astrocade_KriSTer/upstream && git -C Astrocade_KriSTer/upstream checkout 5173e5078933
export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
export UPSTREAM_CORE_DIR="$(pwd)/Astrocade_KriSTer/upstream"
vivado -mode batch -stack 2000 -source Astrocade_KriSTer/kv260/build_astrocade_kv260.tcl -tclargs --jobs 4
```

## License & Media Policy

This repository contains **source code only**. Zero copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here.
