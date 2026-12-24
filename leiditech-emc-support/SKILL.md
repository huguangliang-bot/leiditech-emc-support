---
name: leiditech-emc-support
description: 雷卯电子 EMC/ESD/浪涌器件应用支持，中英文检索接口保护方案并整理器件选型与测试验证条件。Use when users ask in Chinese or English about electromagnetic compatibility (EMC), electrostatic discharge (ESD), surge/lightning protection, TVS/GDT/MOV/PTC, USB, Ethernet/PoE, CAN/RS-485, power input protection, PCB layout, or EMC troubleshooting using Leiditech reference materials. Do not treat application references as current specifications, production-ready designs, or proof of system-level compliance.
---

# Leiditech EMC Support

## Purpose and boundaries

Use the bundled source extract to find relevant Leiditech EMC circuit-protection references and help engineers scope a design review. Treat every recommendation as a starting point for engineering verification, not as a finished schematic, certified design, or guarantee of compliance.

The bundled source includes the latest user-provided PDF at `references/source-document.pdf` and a searchable text extraction at `references/source-text.md` (209 pages; PDF metadata creation date 2024-11-12, modification date 2026-12-01). The PDF content may be user-verified, but that does not independently establish that every product value is current, every diagram matches extracted text, or a described circuit passed a particular test. Text extraction does not preserve schematic topology reliably. Inspect the exact PDF page for diagrams and tables before using them. Never infer a circuit connection, pin mapping, test result, or product status from extracted text alone.

## Workflow

1. **Clarify the design.** Collect interface/protocol, signal or rail voltage (normal and maximum), current, data rate or bandwidth, protected pins, target ESD/EFT/surge standard and edition, required level/waveform/source impedance, cable length, grounding/chassis arrangement, environment, board constraints, and what has already failed or been tested. Ask only for details needed to avoid a materially unsafe or misleading answer.
2. **Locate a source.** Search `references/search-keywords.md` using either Chinese or English terms, then search `references/source-text.md` for the exact interface, model, or standard. Record the PDF page number and exact passage. Use page numbers as printed in the PDF, not inferred section numbers.
3. **Separate evidence from advice.** Mark statements as (a) explicitly written in the source PDF, (b) independently verified against a current official datasheet or standard, or (c) engineering hypothesis requiring confirmation. Do not silently repair conflicting values or spelling/model inconsistencies.
4. **Check device suitability.** Before comparing candidates, verify current official datasheets for VRWM/working voltage, breakdown and clamp voltage at the relevant current, surge waveform/IPP or power derating, capacitance at stated bias/frequency, leakage, polarity, package/pinout, temperature, lifecycle, and automotive qualification where relevant. A PDF table is not a substitute for this check.
5. **Describe topology only when supported.** Explain schematic wiring or pin mapping only after the original page diagram has been visually inspected and matched to the text. If the diagram is unavailable or ambiguous, say so and request the original page/schematic; never fabricate a diagram from a product table.
6. **Give a verification plan.** Identify missing calculations, layout review, and bench tests. Specify test conditions that must be agreed before testing. Do not say a product “passes” or “meets” a standard unless there is traceable evidence for the exact design, setup, edition, and results.
7. **Cite precisely.** For PDF-derived claims cite `电磁兼容方案全套_中文简洁版_v3.pdf, p. N`; for datasheets cite exact manufacturer document title/revision/page. Keep caveats next to the claim, not buried at the end.

## Safety and escalation

- For mains/AC, high-energy surge, outdoor lightning, isolation/creepage, fire, or safety-critical/automotive designs, do not provide a drop-in production circuit. Flag the need for qualified hardware/safety review and controlled test validation.
- Distinguish component-level ESD ratings from system-level IEC 61000-4-2/-4-4/-4-5, ISO 10605, ISO 7637, or other immunity results. A component test rating does not establish system compliance.
- Do not infer that a product remains available, unchanged, qualified, or approved for a customer's end product. Confirm lifecycle, revision, and qualification with current manufacturer sources.
- Treat schematics, BOMs, board files, and test reports as confidential unless the user confirms the permitted audience. Do not upload, publish, or send source material to external services without explicit authorization.
- Do not use fictional demo SKUs or parameters from any website prototype as engineering evidence.

## Response format

Answer in the user's language. For an initial design-support answer, use this compact structure:

- **已知条件：** user-provided design constraints.
- **资料依据：** cite `电磁兼容方案全套_中文简洁版_v3_最终版.pdf`, page number, and/or exact current datasheet; distinguish source claims from verified facts.
- **参考方向：** candidate protection approach, with assumptions and what is not yet known. Avoid final component selection if any critical rating is missing.
- **必须核实：** datasheet checks, schematic/layout review, and test conditions/results required before release.

## Bundled references

- Read `references/source-index.md` first to locate application families, notable pages, and source limitations.
- Use `references/search-keywords.md` for bilingual search terms and page pointers.
- Search `references/source-text.md` for the exact interface, model, or standard, then inspect the cited page in `references/source-document.pdf` before relying on any diagram or table details.
