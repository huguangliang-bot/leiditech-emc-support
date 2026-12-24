# PDF Source Index / PDF资料索引

## Source and extraction limits

- Latest source: user-provided `电磁兼容方案全套_中文简洁版_v3_最终版.pdf`, bundled as `source-document.pdf`. The prior original and intermediate `...修订版.pdf` are superseded.
- PDF length: 209 pages; metadata creation `2024-11-12`, modification `2026-12-01` (timestamps are metadata, not a controlled release date).
- SHA-256 of the latest supplied PDF: `76AAC715EC3BF26F0206B8D6678855EC21998DE3CDA6C5379D354434F4369F37`
- `source-text.md` contains a fresh text extraction with page markers. It is a search aid, not a replacement for the bundled original PDF.
- Many pages contain diagrams as images; text extraction cannot establish connection topology, layout, pin mapping, or complete table values. Inspect the matching PDF page before interpreting them.
- The user provided this file as the latest/final revision. The earlier source was described as verified; do not assume every change in this revision has been independently re-tested or that products remain current.
- Claims and ratings are only what the PDF states. Inspect original diagrams and confirm critical details against current datasheets, controlled test reports, and the responsible engineering team.

## Page map

| PDF pages | Topic |
|---|---|
| 1-8 | Table of contents: signal interfaces, power interfaces, industry applications |
| 9-27 | USB 2.0/3.x/USB4, Type-C and USB-PD |
| 28-47 | Ethernet, 10G/Gigabit/Fast Ethernet, PoE and automotive Ethernet |
| 48-64 | Analog video/audio, MIPI, LVDS, HDMI, DVI and VGA |
| 65-82 | SIM/SD/MMC/Profibus/eSATA, IO/UART and keyboard |
| 83-88 | CAN, isolation/filtering and surge protection |
| 89-104 | RS-485/RS-422/RS-232 and isolation/surge protection |
| 105-123 | RF/Wi-Fi/NB-IoT/GPS, coaxial/video/telephone/LIN/NFC/TTL/HD-SDI |
| 124-160 | DC rails, battery/automotive power, 24/48/64V and DC surge protection |
| 161-163 | AC 110/220/380V input protection (safety-critical; escalate) |
| 164-185 | LED rectification, USB-PD, reverse-polarity, DC-DC, SiC charging and vehicle ignition |
| 186-209 | PLC, 4-20mA sensors, Bluetooth/TWS, radar, LED, display, GaN and wearable applications |

## Useful starting pages

- **USB 2.0 ESD/filtering:** pp. 9-12; the text lists SR05/SR05W/LC0502D6 and optional PTC/common-mode components. Ratings differ between nearby方案; do not merge them.
- **USB3/Type-C and high-speed ESD:** pp. 13-23; source discusses low-capacitance options and USB 3.1 Gen 2 constraints. Verify current capacitance and pinout from the datasheet.
- **USB-PD/USB4:** pp. 24-27 and 166-172; source contains multiple voltage-specific parts and topology illustrations. Check exact page diagrams and present-day USB-PD requirements.
- **Ethernet/PoE surge:** pp. 28-46; includes indoor/outdoor distinctions, staged protection, GDT/MOV/TVS combinations and stated IEC test conditions. Outdoor/lightning claims need exact setup and report.
- **Automotive Ethernet:** p. 47; source lists PESD2ETH100-T and a common-mode component. Validate qualification and the actual PHY/connector layout.
- **CAN:** pp. 83-87; source lists SMC24/SD24C and a separate TSS surge solution. Keep ESD and surge use cases distinct.
- **RS-485/RS-422:** pp. 89-97; includes ESD-only and staged GDT/TVS/TSS examples, plus isolation. Verify bus common-mode/fault conditions and exact test waveform.
- **DC 24V surge:** pp. 144-149; p.147 describes a traditional staged approach; pp.148-149 describe an alternate LM1K24CA concept and source-claimed 2kV/32V observations. The extract omits enough setup detail that this is not a verified design.
- **48V outdoor/DC and DC64V:** pp. 154-160; contains multiple simplified/staged options and test-level claims. Review the original diagrams, coordination, and actual source impedance before use.
- **AC mains:** pp. 161-163; MOV/GDT example tables. Do not provide a production-ready circuit from this source; require qualified safety review.
- **PLC:** pp. 186-188; p.186 text notes D1/D2 bidirectional TVS, signal connection after RV1, two differential-mode inductors L1/L2, 1:1 transformer T1, and a safety capacitor C1. The exact wiring and safety-capacitor class must be read from the original figure and confirmed by the design owner.
- **Board layout:** p.129 includes general TVS/ESD placement and return-path recommendations. Treat as general guidance; review actual PCB stack-up and current loops.
- **TWS/headphones:** pp. 194, 207-209; application-specific suggested parts and tables. Validate product revisions and every interface's maximum voltage.

## Retrieval and citation

Search `search-keywords.md` with Chinese or English terms, then search `source-text.md` with the exact interface, section number, model, or standard. Cite the page marker exactly, e.g. `电磁兼容方案全套_中文简洁版_v3_最终版.pdf, p. 186`. If a statement is not in extracted text, do not infer it from the page title; inspect `source-document.pdf`. When the original page cannot be inspected, explicitly say the topology/details remain unverified.
