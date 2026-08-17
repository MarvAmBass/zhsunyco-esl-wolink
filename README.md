# Wolink BLE E-Paper Labels

Home Assistant integration for Wolink BLE electronic shelf labels (ESL). Discovers, connects to, and pushes custom-rendered content to e-paper price tags over Bluetooth Low Energy — fully local, no cloud required.

## Features

- **Auto-discovery** — detects nearby Wolink ESL devices via Bluetooth advertisement (service UUID, manufacturer id `48042`, or `WLA*` name)
- **Multiple device models** — see the table below; all 4-colour (Black / White / Red / Yellow)

## Supported devices

| Key | Model | Size | Resolution |
|-----|-------|------|------------|
| `266` | BLE-266BWRY | 2.66" | 296 × 152 |
| `290` | BLE-290BWRY | 2.90" | 296 × 128 |
| `350` | BLE-350BWRY | 3.5"  | 384 × 184 |
| `420` | BLE-420BWRY | 4.2"  | 400 × 300 |
| `750` | BLE-750BWRY | 7.5"  | 800 × 480 |

Profiles live in [`zhsunyco_esl/models.py`](zhsunyco_esl/models.py) — adding a new
label is a small, reviewable change there. See [`NOTICE.md`](NOTICE.md) for how the
device library is maintained in this fork.
- **`drawcustom` service** — render layouts from a list of drawing elements (text, icons, shapes, QR/barcodes, images, charts, progress bars) with Jinja2 template support
- **`send_image` service** — push an image file directly with optional Floyd-Steinberg dithering
- **Live preview** — image entity shows the current display content as PNG
- **Robust BLE** — dual-path retry with advertisement-window awareness for reliable writes to sleeping devices

## Entities

| Entity | Type | Description |
|--------|------|-------------|
| Display | Image | Live preview of current content; exposes `display_width`/`display_height` attributes |
| Refresh Display | Button | Re-sends the last cached image |
| Display Status | Sensor | idle / sending / success / error |
| Display Resolution | Sensor | e.g. "296x128" |
| Last Refresh | Sensor | Timestamp of last successful write |

## Services

### `wolink_esl.drawcustom`

Renders a payload of drawing elements and pushes the result to the display. Compatible with the [E-Ink Display Manager](https://github.com/shorti1996/eink-display-manager) orchestration layer and the [OpenEPaperLink](https://github.com/OpenEPaperLink/Home_Assistant_Integration) drawcustom element format.

Supported element types: `text`, `multiline`, `icon` (MDI), `line`, `rectangle`, `ellipse`, `circle`, `arc`, `dlimg`, `qrcode`, `barcode`, `progress_bar`, `diagram`, `plot`, `rectangle_pattern`.

### `wolink_esl.send_image`

Sends an image file to the display with optional dithering.

## 3D-printable mounting bracket

The [`3d-print/`](3d-print/) folder contains a 3D-printable bracket for mounting the labels:

- [`Zhsunyco_Bracket_40mm.stl`](3d-print/Zhsunyco_Bracket_40mm.stl) — 40 mm bracket

Print it on any standard FDM printer (e.g. in PLA or PETG) and use it to mount a label on a wall or shelf.

## Installation

Requires [HACS](https://hacs.xyz/docs/use/) (Home Assistant Community Store).

1. [Add this repository as a custom repository](https://hacs.xyz/docs/faq/custom_repositories/) in HACS (category: **Integration**).
2. Install **Wolink BLE E-Paper Labels** from the HACS store.
3. Restart Home Assistant.
4. The integration auto-discovers nearby Wolink ESL devices via Bluetooth, or you can add one manually by MAC address.

## About this fork

Forked from [shorti1996/zhsunyco-esl-wolink](https://github.com/shorti1996/zhsunyco-esl-wolink).
Upstream is auto-published from a private monorepo and ships the device library as a
pre-built wheel; this fork vendors that library as source so device profiles and
protocol fixes can be maintained in the open. See [`NOTICE.md`](NOTICE.md).
