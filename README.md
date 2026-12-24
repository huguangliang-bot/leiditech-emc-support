# Leiditech 雷卯 EMC/ESD/Surge Protection Skill

AI skill and application reference for hardware engineers searching EMC (electromagnetic compatibility / 电磁兼容), ESD (electrostatic discharge / 静电放电), surge/lightning protection (浪涌/防雷), TVS, and interface protection circuits. Search in Chinese or English; the bilingual keyword index maps topics to PDF pages. This is design support, not a production-ready design or system-level compliance guarantee.

## Contents

- `leiditech-emc-support/` — Skill source and bundled references.
- `leiditech-emc-support.skill` — distributable Skill package.
- `leiditech-emc-support/references/source-document.pdf` — latest 209-page `电磁兼容方案全套_中文简洁版_v3_最终版.pdf`.
- `leiditech-emc-support/references/source-index.md` — bilingual page map and evidence limitations.
- `leiditech-emc-support/references/search-keywords.md` — Chinese/English search terms, acronyms, synonyms, and page pointers.
- `leiditech-emc-support/references/source-text.md` — freshly extracted searchable text; consult the original PDF for diagrams and tables.

## Use

Download the `.skill` package or use the `leiditech-emc-support/` folder in a compatible skill-enabled agent. Search `search-keywords.md` in Chinese or English, then inspect the exact source PDF page, verify current official datasheets, and validate the final system under the applicable test setup. A component ESD rating does not prove end-product compliance.

## Source fingerprint

The latest bundled PDF is identified by SHA-256:

`76AAC715EC3BF26F0206B8D6678855EC21998DE3CDA6C5379D354434F4369F37`

## Search keywords / 搜索关键词

EMC protection, electromagnetic compatibility, 电磁兼容, EMC整改; ESD protection, electrostatic discharge, 静电防护, 静电放电; surge protection, lightning protection, transient, 浪涌保护, 防雷; TVS diode, transient voltage suppressor, ESD suppressor; GDT gas discharge tube, MOV metal oxide varistor, PTC resettable fuse, TSS thyristor surge suppressor, common-mode choke, 共模电感.

USB, USB 2.0, USB 3.0, USB 3.1 Gen 2, USB4, USB Type-C, USB-C, USB Power Delivery, USB-PD, VBUS, HDMI, DVI, VGA, LVDS, MIPI, Ethernet, 10G Ethernet, Gigabit Ethernet, Fast Ethernet, PoE, automotive Ethernet, CAN bus, CAN FD, RS-485, RS-422, RS-232, UART, LIN bus, FlexRay, Profibus, I2C, SPI, JTAG, eSATA, SIM card, SD card, TF card, MMC, RF antenna, Wi-Fi, NB-IoT, GPS, NFC, coaxial, RJ11, CVBS, HD-SDI.

DC power, AC mains, 12V/24V/48V power, automotive power, reverse polarity protection, PLC power-line communication, 4-20mA sensor, LED lighting, TWS earbuds, Bluetooth speaker, radar module, display ESD, GaN, SiC, EV charger, semiconductor protection circuits.
