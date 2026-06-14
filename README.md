# Terra-VLEO 🛰️

**A 12U CubeSat architecture for facility-level atmospheric emissions attribution at 117 m GSD using VLEO optics, UV-Vis DOAS, and on-orbit edge AI.**

---

## Overview

Terra-VLEO is a mission concept for a 12U CubeSat flying at **300 km Very Low Earth Orbit (VLEO)** to enable real-time, facility-level detection and attribution of NO₂ and SO₂ emissions. Where current state-of-the-art sensors like TROPOMI (Sentinel-5P) offer a 5.5 km × 3.5 km pixel footprint — blending the emissions of entire industrial corridors — Terra-VLEO resolves individual stacks, furnaces, and vessels at **117 m GSD** using a commercial off-the-shelf 15 mm C-mount lens.

The system compresses 40 MB raw multispectral cubes to 50–75 kB georeferenced JSON telemetry packets onboard, achieving end-to-end latency of **under 7.5 seconds** from overpass to customer API.

---

## Key Capabilities

| Parameter | Value |
|---|---|
| Orbit altitude | 300 km (VLEO) |
| Ground Sample Distance | 117 m |
| Orbital period | 90.5 minutes |
| Ground swath | 234 km |
| Constellation size | 12 satellites (Walker, 53° inclination) |
| End-to-end latency | < 7.5 seconds |
| On-orbit inference time | 750 ms (critical path) |
| Data compression ratio | ~800:1 (40 MB → 50–75 kB JSON) |
| Mission design life | 3 years |

---

## Instrument Suite

### Optical Payload — CMV4000 CMOS
Five spectral bands via a 15 mm C-mount objective:

| Band | Wavelength | Purpose |
|---|---|---|
| Band 2 | 440 nm | NO₂ DOAS absorption peak |
| Band 3 | 470 nm | PM₂.₅ / aerosol scattering baseline |
| Band 4 | 550 nm | PM₁₀ reference AOD channel |
| Band 5 | 660 nm | Surface contrast / NDVI red channel |
| Band 6 | 860 nm | NIR / NDVI channel |

### UV Spectrometer — Hamamatsu UV CCD
Detects **SO₂** via absorption features in the **312–326 nm** window. A UV-grade fused silica beam splitter directs 10–15% of incoming UV flux to this secondary detector without degrading the VNIR path. Mass < 150 g, power < 1 W.

### Thermal Channel — FLIR Lepton 3.5
LWIR microbolometer (8–14 µm) providing **22 m GSD** thermal imagery at < 1.1 W. Fused with NO₂ column density maps for unambiguous combustion source attribution.

---

## Mission Architecture

### VLEO Geometry
Operating at 300 km rather than the conventional 600 km LEO halves the slant range and achieves the same 117 m GSD with a 15 mm lens instead of a custom 30 mm telescope — reducing payload volume by up to 8×.

**Slant range:**
```
Rs = h / cos(20°) = 300 / cos(20°) ≈ 319.25 km
```

**Required focal length:**
```
f = (Rs × pixel_pitch) / GSD = (319,250 m × 5.5 µm) / 117 m ≈ 15 mm
```

### Power Management (Three-Phase Duty Cycle)
- **Mode A — Observation:** Thruster off; payload + ADCS draws ~77 W of 105 W solar output; remainder charges battery.
- **Mode B — Station-keeping:** Payload off; ThrustMe NPT30-I2 iodine thruster at 70 W; 10 W margin.
- **Eclipse Phase:** 100 Wh battery powers 21 W avionics + heaters; thruster at half-power (35 W) for 45 min to correct orbital asymmetry (~42% DoD).

### Propulsion
**ThrustMe NPT30-I2** iodine electric thruster. Iodine is solid at room temperature, requiring no pressurized tank — enabling SpaceX Falcon 9 rideshare compliance and eliminating the primary payload safety concern of inadvertent depressurization.

### ADCS
**Blue Canyon Technologies XACT-100** — star tracker with sub-arcminute pointing accuracy, 3-axis control via reaction wheels and magnetorquers. Processing runs on the XACT-100's dedicated processor (isolated from the Jetson Orin Nano) to avoid inference pipeline latency.

---

## Edge AI & Data Pipeline

### Processing Stack (NVIDIA Jetson Orin Nano)
Four-stage DSP pipeline before inference:

1. **Radiometric correction** — dark frame subtraction, focal plane temperature compensation
2. **Spectral unmixing + TOA conversion** — deinterleave 5 bands, convert to Top-of-Atmosphere radiance
3. **Geometric correction** — solve 234 km swath-to-ground homography
4. **Jitter correction** — frequency domain phase correlation across spectral bands

### Inference (TensorRT INT8, 750 ms critical path)
Three tasks run in parallel via TensorRT layer fusion:
- **NO₂ VCD estimation** — DOAS neural network trained on SCIAMACHY/TROPOMI spectra
- **AOD estimation** — PM₂.₅/PM₁₀ from 470 nm + 550 nm channels
- **NDVI estimation** — agricultural proxy from NIR/Red channels

Parallel CUDA kernels handle SO₂ DOAS fitting (312–326 nm, ~100 ms) and LWIR anomaly detection (~30 ms) concurrently with the main inference graph.

### SEU Mitigation (Software-Only)
- TensorRT weights stored on radiation-hardened FRAM; reloaded on anomaly detection
- Inference anomalies flagged with output value of 0
- Hardware watchdog on Connect Tech Boson carrier board (5 s heartbeat timeout)
- All telemetry packets SHA-256 hashed; failed checksums rejected before iOBC queuing

---

## Data Products

| Product | Source | Application |
|---|---|---|
| NO₂ vertical column density | 440 nm DOAS | Industrial activity monitoring, CBAM compliance |
| SO₂ vertical column density | 312–326 nm DOAS | MARPOL Annex VI enforcement, power plant monitoring |
| PM₂.₅ proxy | 470 nm AOD | Air quality assessment |
| PM₁₀ proxy | 550 nm AOD | Air quality assessment |
| NDVI | Red + NIR | Agricultural commodity forecasting |
| Thermal anomaly maps | LWIR 8–14 µm | Combustion source attribution |

---

## Commercial Applications

- **EU Carbon Border Adjustment Mechanism (CBAM)** — tamper-proof atmospheric verification of carbon-intensive imports
- **IMO MARPOL Annex VI** — real-time SO₂ monitoring over Emission Control Areas, cross-referenced with AIS vessel data
- **Voluntary Carbon Markets (VCS / Gold Standard)** — independent MRV for emission reduction and afforestation claims
- **Quantitative Finance** — sub-10-second industrial production index for steel, cement, and petrochemicals; PMI proxy for Southeast Asia

---

## Mass & Power Budget Summary

| Sub-system | Mass |
|---|---|
| Dry mass (all sub-systems) | 13.15 kg |
| System margin (30%) | — |
| Launch mass | 17.10 kg |
| Platform capacity | 24.00 kg |
| Residual margin | **6.90 kg** |

---

## Regulatory Compliance Targets

- SpaceX Falcon 9 Rideshare (iodine propulsion, no pressurized gas)
- EU Regulation 2023/956 (CBAM)
- IMO MARPOL Annex VI
- Verra VCS Standard

---

## Roadmap

- [ ] Phase B radiation testing — validate software SEU mitigation stack for 3-year VLEO mission
- [ ] Optics bench testing — UV beam splitter efficiency and SNR at 312–326 nm SO₂ window
- [ ] NPT30-I2 qualification per SpaceX Falcon 9 Payload Integration requirements
- [ ] DOAS neural network training dataset augmentation (SCIAMACHY + TROPOMI spectra; low column density bias correction)
- [ ] Customer API integration — Tier 1 financial and regulatory clients
- [ ] IN-SPACe licensing and constellation deployment

---

## Team

Research collaboration across:
- **IISER Berhampur** and **IISER Pune** — atmospheric science and DOAS retrieval
- **Indira Gandhi Institute of Technology, Sarang (IGIT)** — systems engineering (CS, ECE, Mechanical, Electrical)
- **AJ Institute of Engineering & Technology, Mangaluru**
- **Bhadrak Engineering School & Technology**

Presented at the **Indian Space Congress**.

---

## References

1. NASA GES DISC — Sentinel-5P TROPOMI NO₂ L2 Product V2
2. Platt & Stutz — *Differential Optical Absorption Spectroscopy*, Springer, 2008
3. Theys et al. — Algorithm theoretical baseline for Sentinel-5P SO₂ product, *AMT*, 2017
4. Bogumil et al. — SCIAMACHY molecular absorption spectra, *J. Photochem. Photobiol. A*, 2003
5. ams CMOSIS CMV4000 datasheet
6. Hamamatsu S10420 UV CCD datasheet
7. FLIR Lepton 3.5 datasheet
8. ThrustMe NPT30-I2 documentation
9. Blue Canyon Technologies XACT-100 datasheet
10. EU Regulation 2023/956 (CBAM)
11. IMO MARPOL Annex VI
12. Verra VCS Standard

---

*Terra-VLEO — turning atmospheric chemistry into a real-time industrial intelligence signal.*
