> Native SHA-256 continuation. [Source repository at original commit](https://github.com/nikiminchev/precision-ceramic-mixer-taps/tree/2b86a854a222588448334ea0b9fb414fad5d46d8); historical commits, branches, releases and discussions remain in the original repository. See [migration record](MIGRATION.md).

# Precision ceramic mixer taps

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md)

**Version 0.1.1 · 20 December 2026 · Open research proposal (not experimentally validated)**

## 1. Objective

Investigate materials and surface treatments for the sliding, sealing discs of single-lever ceramic mixer cartridges, with the aim of achieving finer, smoother and more repeatable adjustment of both water flow and temperature. The central proposal is to investigate polished zirconia (ZrO₂) with a diamond-like carbon (DLC) coating, alongside meaningful alternatives.

Fine control means that a small intentional handle movement produces a small, predictable and reproducible change in water delivery, without sticking, sudden jumps or unintended drift. Low operating force alone is not enough.

## 2. State of knowledge and research hypotheses

Ziegler et al. (2023) [1](REFERENCES.md#ref-1) studied alumina contacts representative of mixer cartridges at different temperatures and with different lubricants. Their published abstract reports a friction–wear trade-off: easier motion need not mean longer service life. Oerlikon Balzers (2022) [2](REFERENCES.md#ref-2) discussed ta-C coatings for ceramic faucet seal discs; an undated manufacturer brochure (document HQ129EN, code 1905) describes its commercial BALINIT® MILUBIA ta-C coating for mixer tap and thermostat discs and reports reduced operating force, wear and limescale deposition [5](REFERENCES.md#ref-5). Those are supplier-reported benefits, not independent confirmation.

Thus, neither ceramic sliding-disc mixers nor DLC coating of their discs are claimed as this project's original inventions. The contribution proposed here is a comparative research programme focused on reproducible fine control and the specific hypothesis of DLC-coated zirconia, tested against relevant alternatives. No superiority, novelty, patent clearance, safety certification or measured performance is claimed; the cited sources do not establish the proposed combination's effectiveness.

| Candidate | Research rationale and open questions |
|---|---|
| A — Polished alumina (Al₂O₃), uncoated | Reference material; establish baseline friction, wear and leakage with an appropriate lubricant. [1](REFERENCES.md#ref-1) |
| B — Polished zirconia (ZrO₂), uncoated | Potential toughness advantage; test water-related ageing, surface finish, friction, wear and cost for the selected grade. [6](REFERENCES.md#ref-6) [11](REFERENCES.md#ref-11) |
| C — Silicon carbide (SiC), uncoated | Candidate for wear resistance; test actual friction, manufacturability, seal quality and cost. [7](REFERENCES.md#ref-7) |
| D — Alumina + DLC | Separate the coating effect from the change of ceramic substrate. [2](REFERENCES.md#ref-2) [5](REFERENCES.md#ref-5) |
| E — Zirconia + DLC | Primary hypothesis: a compatible coating may reduce stick–slip while retaining seal integrity; investigate adhesion, wear debris, residual stress and ageing. |

DLC is a family, not a single material. [8](REFERENCES.md#ref-8) Record its composition (e.g. ta-C), thickness, deposition method, interlayer, counterface, substrate grade, surface roughness/flatness and residual stress. Test defined coated/uncoated disc pairs rather than assuming results apply to every pairing. Compare suitable potable-water-compatible lubrication strategies under the same conditions.

**H1:** A qualified DLC-coated zirconia pair may lower breakaway friction and reduce the difference between starting and moving resistance, enabling smaller reproducible handle movements than reference A.

**H2:** Carefully shaped flow ports and an appropriate handle-to-disc transmission may improve the hydraulic resolution independently of material.

**H3:** Any improvement must persist after representative wear, water chemistry exposure and inactivity without compromising sealing, setting stability or health protection. Failure of any hypothesis is a valid result.

## 3. Material performance is not hydraulic resolution

The material pair, lubricant, flatness, preload and mechanical guides determine the force and continuity of motion. The geometry of the hot and cold ports, lever kinematics, backlash and supply conditions determine how that movement changes flow and mixing.

Earlier technical disclosure: Daniel Meylan's published UK patent application GB2108634A (1983) [9](REFERENCES.md#ref-9) describes ceramic discs with interacting apertures and relative rotational/translational movement for regulating flow and mixing. This is prior art, not a patent-rights or performance finding.

Record handle coordinates x (opening) and y (mixing), hot/cold inlet flows Qh and Qc, and outlet temperature T. Total flow Q = Qh + Qc. For steady, ideal mixing with comparable water properties and negligible heat loss, T ≈ (Qh·Th + Qc·Tc)/(Qh + Qc), for Q > 0. Measure actual outlet temperature instead of relying on this approximation. This is a simplified consequence of steady-state mass and energy conservation, not a measured result or a third-party cartridge model.

Map Q(x,y) and T(x,y) at controlled inlet pressures and temperatures. Examine small bidirectional increments, local sensitivity, cross-coupling, hysteresis and unintended motion. Shape the ports and mechanism to achieve useful control near low flow and in the desired temperature range, without sacrificing usable full-flow capacity or reliable shutoff.

## 4. Proposed experimental protocol

1. **Pre-register:** select ceramic grades, contact pairs, lubricant, geometry, preload, pressure/temperature ranges, water hardness and chemistry, tolerances, dwell times, life cycles and acceptance margins before measuring. Set sample size using pilot variability; use multiple independently manufactured specimens and randomised test order. Record instrument uncertainty.
2. **Screen materials:** use representative contact pressure and sliding speeds, recording breakaway and moving friction, stick–slip, wear, surface changes, coating adhesion and debris in representative wet and lubricated conditions. Coupon tests are screening only.
3. **Isolate material effects:** compare A–E in geometrically matched cartridges with controlled assembly and lubricant. Characterise any unavoidable differences in flatness, roughness or preload.
4. **Optimise geometry separately:** compare port shapes and transmission ratios on the best qualified material pairs; include the original geometry as control.
5. **Test complete cartridges:** use an isolated instrumented water bench. Repeat opening/closing and hot/cold sweeps, including fine increments, direction reversals, low-flow operation, different inlet pressure/temperature conditions, long dwell and wear cycling. Repeat measurements after ageing with representative water hardness and cleaning/chemical exposure.
6. **Measure and report:** record peak breakaway and steady moving handle torque (N·m), their difference, apparent jump size and backlash (degrees or mm), minimum reliably distinguishable changes of Q (L/min) and T (°C), hysteresis and drift, leakage (mL/min), wear and debris, coating integrity, pressure/temperature conditions and measurement uncertainty. Record both directions and repeated trials.
7. **Evaluate:** compare estimates and uncertainty against the reference and the pre-registered margins. A candidate advances only if it improves useful adjustment resolution and retains safe, stable, leak-tight operation and acceptable durability. Consider manufacturing cost and ease of maintenance; do not rank candidates by friction alone.

## 5. Safety and limits

This repository is a research proposal, not a certified product, manufacturing drawing or repair instruction. Do not install experimental parts in household or potable-water systems. Use an isolated, appropriately protected laboratory bench; manage hot water, pressure, leakage and scalding risks. Assess the whole wetted assembly, including coatings, interlayers, lubricants, seals and released wear particles.

Applicable potable-water and product conformity rules must be verified for the target market. Relevant starting points include Article 11 of Directive (EU) 2020/2184 [3](REFERENCES.md#ref-3) and NSF/ANSI/CAN 61 [4](REFERENCES.md#ref-4). Compliance cannot be inferred from a generic ceramic or coating designation. Test migration, relevant health effects, microbial growth where applicable, coating integrity and mechanical safety; obtain the required evaluation or certification before intended use.

For mechanical performance, EN 817:2024/AC:2025 (see the BS EN 817:2024 scope) [10](REFERENCES.md#ref-10) is a relevant starting point for applicable type tests, including hydraulic performance, tightness, pressure resistance and endurance. It does not cover the final wetted materials; compliance has not been assessed.

## 6. Open research and reproducibility

Publish methods, calibration, raw observations, analysis, uncertainty, sample failures, negative results, changes of protocol and independent replication. Distinguish observations, hypotheses and validated conclusions. Invite materials scientists, tribologists, plumbing engineers, manufacturers and accessibility specialists to review or replicate the work. Use Git history to preserve revisions. Disclose conflicts of interest and relevant limitations; do not suppress knowledge or adverse findings.

No experimental data are included in this initial release. The shared [references](REFERENCES.md) identify supporting literature and safety frameworks, not proof of the central hypothesis.

Citation policy: cite the original study, inventor, manufacturer or issuing body next to each attributable claim; distinguish peer-reviewed work, patent disclosure, manufacturer claims and regulatory material. Do not treat repeat publications from the same supplier as independent evidence. Identify what was actually consulted and its limits; do not reproduce third-party tables or figures without permission. Credit earlier contributions even when a new hypothesis or experimental method is proposed.

## 7. Licence

Original repository documentation is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Attribution: “Precision ceramic mixer taps project contributors”, with the source repository and version when available. Redistribution and adaptation, including commercial reuse, are permitted subject to the licence terms. Third-party sources retain their respective rights. CC BY 4.0 does not grant patent or trademark rights; no hardware design files or software are released in this version. Consult the full [legal text](https://creativecommons.org/licenses/by/4.0/legalcode.en).

## Development environment

This work is developed on Linux: Fedora Linux with the XFCE desktop environment (main work machine, zephyrus), with heavy computations on a home compute server (white-server).

The author also hopes to move his smartphone to a **Jolla** phone: a European, Linux-based device (Sailfish OS) with user-replaceable modules, including a replaceable back cover and battery. A specific wish for such a device: two cameras placed far apart on the body, allowing software-based determination of the distance to objects (wide-baseline stereo depth).

**If not me, who? If not today, when?**
