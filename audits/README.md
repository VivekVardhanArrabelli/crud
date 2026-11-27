# Critical-infrastructure open-source security audits

Defensive audits of open-source protocol stacks and engineering tools that sit
on power-grid, smart-metering and water-utility data paths. Targets were chosen
for being widely embedded, close to operations, and thinly maintained.

**This repository is public. Vulnerability details, proofs of concept and
patches for unfixed issues are deliberately *not* committed here.** They are
handed to the maintainers privately and are published only after a fix ships or
a coordinated-disclosure deadline passes.

## Targets

| Slug | Software | Role in infrastructure | Upstream state |
|---|---|---|---|
| `lib60870` | mz-automation/lib60870 | IEC 60870-5-101/104 telecontrol between RTUs/substations and load dispatch centres | small vendor team |
| `libiec61850` | mz-automation/libiec61850 | IEC 61850 MMS / GOOSE / Sampled Values in substation automation | small vendor team |
| `gurux-dlms-c` | Gurux/GuruxDLMS.c | DLMS/COSEM (IEC 62056, IS 15959) in smart-meter firmware and head-end systems | small vendor team |
| `libmodbus` | stephane/libmodbus (+ 3cky/mbusd) | Modbus RTU/TCP in pump stations, gateways, meters, SCADA front-ends | single maintainer |
| `opendnp3` | dnp3/opendnp3 | DNP3 master/outstation in RTUs and gateways | archived, end-of-life |
| `synchrophasor` | iPDC (IIT Bombay), pyPMU, openPDC parser | IEEE C37.118 PMU/PDC for wide-area grid monitoring | unmaintained / research |
| `mbus` | rscada/libmbus, wmbusmeters | Wired and wireless M-Bus reading of water/heat/gas meters | sparse |
| `epanet` | OpenWaterAnalytics/EPANET, SWMM | Hydraulic engines behind water-distribution and sewer design/operations tools | volunteer |
| `field-stacks` | cwalter-at/freemodbus (+ vendored forks), OpenPLC runtime | Modbus slave stack copied into device firmware; open soft-PLC | dormant / small |

## Process

See [METHODOLOGY.md](METHODOLOGY.md): attack-surface mapping, line-by-line
review of every parser, sanitizer builds, purpose-written fuzz harnesses,
local-only proof of each bug, a verified patch, variant analysis, and a private
disclosure report per project.
