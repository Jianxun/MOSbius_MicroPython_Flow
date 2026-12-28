# MOSbius MicroPython Flow

Programs the MOSbius chips from a Raspberry Pi Pico. It turns a JSON circuit configuration into a bitstream and shifts it into the chip.

**`V1/` and `V2/` are separate flows for different chips.** Never mix their files, configurations or tools.

## Layout

- `README.md`: overview and how to copy a flow to the Pico. Read it first.
- `V1/`: `MOSbius.py`, `main.py` and `connections.json`.
- `V2/`: `main.py`, `config.json` and the runtime in `lib/`.
- `V2/tools/`: host tools, validators and the reference configuration. See its `README.md`.
- `scripts/upload_runtime.sh`: uploads one flow to a connected Pico with `mpremote`.

## Commands

Run these from the repository root. V2's host tools need only Python 3.

- **Check the register maps:** `python3 V2/tools/validate_register_equations.py` and `python3 V2/tools/validate_sizing_equations.py`
- **Build a bitstream:** `python3 V2/tools/bitstream_generator.py V2/tools/config_ref.json /tmp/bitstream.txt --order asc`. Its SHA-256 must match the one in `V2/tools/README.md`.

Give the generator an output path. Without one it overwrites the tracked `V2/tools/bitstream.txt`.

## Rules

- Pin names appear in two maps in `V2/lib/` and two in `V2/tools/chip_config_data/`. Change all four together, along with `V2/tools/config_ref.json`.
- Code in `V2/lib/` must run on MicroPython as well as desktop Python.
- Don't upload to a Pico unless asked.

## Related projects

- [MOSbius_LTspice_Library_v2](https://github.com/Jianxun/MOSbius_LTspice_Library_v2): LTspice symbols, and a converter from netlists to V2 configurations. It carries its own copy of the V2 runtime, which also accepts names with a `#` suffix, such as `VDD#1`. The runtime here doesn't.
- [MOSbiusV2Tools](https://github.com/peterkinget/MOSbiusV2Tools): SPICE subcircuits for simulating a V2 configuration.
