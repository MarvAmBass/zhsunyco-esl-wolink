# Changelog

## 0.3.0 (fork)

- Vendor the `zhsunyco_esl` device library as source instead of a bundled wheel,
  so device profiles and protocol changes are reviewable and maintainable.
- Auto-discovery: match on manufacturer id `48042` and `local_name WLA*` in
  addition to the Wolink service UUID (some labels never advertise it).
- Add display profile **BLE-420BWRY** (4.2", 400×300, row-major) — verified on
  hardware.
- Add display profile **BLE-266BWRY** (2.66", 296×152) from upstream issue #1.


## v0.2.14

- No user-facing changes


## v0.2.13

- No user-facing changes


## v0.2.12

- refactor: simplify and enhance profile debounce handling, add CI guard tests (ebf65ab)


