# NOTICE

This repository is a fork of
[shorti1996/zhsunyco-esl-wolink](https://github.com/shorti1996/zhsunyco-esl-wolink),
a Home Assistant integration for Zhsunyco / Wolink BLE e-paper shelf labels.

## What changed in this fork

* The device-driver library `zhsunyco_esl`, previously shipped as a **bundled
  pre-built wheel** (`zhsunyco_esl-0.2.14-py3-none-any.whl`), is now **vendored
  as plain source** under [`zhsunyco_esl/`](zhsunyco_esl/). The initial import
  was the wheel's contents *verbatim* (a pure-Python `py3-none-any` wheel — a zip
  of `.py` files, nothing compiled); every change since is a reviewable diff.
  The wheel's upstream source was not public, so vendoring is the only way to
  maintain device profiles and protocol fixes in the open.
* Additional BLE discovery matchers (`manufacturer_id`, `local_name`) so labels
  that do not advertise the Wolink service UUID are auto-discovered.
* Additional display profiles: **BLE-420BWRY** (4.2", 400×300) and
  **BLE-266BWRY** (2.66", 296×152).

## Licensing

The project is licensed **GPL-3.0** (see [`LICENSE`](LICENSE)). The bundled wheel
shipped a GPL-3.0 license file as well (its packaging metadata declared MIT — an
upstream inconsistency; the license *file* it carried is GPL-3.0, which this fork
follows). All original copyright and attribution to the upstream authors is
retained.
