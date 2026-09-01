# CASA CN-235 Wing Box — Structural Design

Independent structural design of a CASA CN-235-reference wing box in CATIA V5: Spars, spar splices, a 27-station rib layout, and outer mold line, sized against a half-span load model built from a free body diagram and shear/moment integration.

**Author:** M. Mushaf Khan — BE Aerospace Engineering, NUST
**Software:** CATIA V5 (Part Design, GSD, Assembly Design)

---

## Overview

The wing of the CASA CN-235 has three visually distinct sections: A rectangular section starting from the root, then a tapered middle section, and then finally, a tapered tip section. This design exercise extends that logic further: Each spar (front and rear) is manufactured as three discrete pieces — a constant-chord center-section from the root to the s1 station (4.2 m), a middle-wing piece from s1 to s2, and an outer-wing piece from s2 to the tip — joined by two splice stations (s1 and s2), each with a bolted joint on both front and rear spar. Front and rear spars are chordwise-located at 18% and 62% of local chord (a torque box ~44% of local chord, sitting just aft of the ~30%-chord thickness peak of both root and tip airfoils). The layout carries 27 rib stations across the half-span, with the outer mold line lofted between a NACA 23015 root and NACA 23012 tip.

<p align="center">
  <img src="Figures/fig1_full_wingbox_assembly.png" width="700"><br>
  <em>Fig. 1 — Full Half-Span Wing Box Assembly: Spars, Splices, Ribs, and Outer Mold Line.</em>
</p>

## Load Basis

Root shear and bending moment were obtained by numerically integrating the net spanwise load (elliptical lift, minus fuel, wing structural weight, and the engine point load) from the free tip inboard to the root.

<p align="center">
  <img src="Figures/fig2_half_span_fbd.png" width="650"><br>
  <em>Fig. 2 — Half-Span Free Body Diagram.</em>
</p>

<div align="center">

| Quantity | Value |
|---|---|
| Root Shear (Design Maximum) | 37.05 kN |
| Root Bending Moment (Design Peak) | 216.84 kN·m |
| Shear at Engine Station (3.5 m), Inboard / Outboard | 21.74 kN / 31.54 kN |
| Wing Self-Weight (Distributed) | 665 kg |
| Root Fuel Cell | 834 kg |
| Auxiliary Fuel Cell | 1,274 kg |
| Engine Point Load | 1,000 kg @ 3.5 m |

</div>

The engine load produces a genuine step discontinuity in shear at the 3.5 m station, not a stress peak, while bending moment stays smooth through that point (only its slope changes) and reaches its true maximum at the root, which governs spar cap sizing.

<p align="center">
  <img src="Figures/fig3_shear_distribution.png" width="480">
  <img src="Figures/fig4_bending_moment_distribution.png" width="480"><br>
  <em>Fig. 3–4 — Half-Span Shear and Bending Moment Distributions.</em>
</p>

## Structural Layout

**Spars & Splices:** Front and rear spar caps/webs are sized in a 7075-T6 / 2024-T351-class aluminum, against a provisional allowable of 300 MPa (bending) / 180 MPa (shear); final alloy, temper, and factor of safety are deferred to a detailed stress phase. Four spar splice joints carry bolted doubler zones with taper transitions beyond the joint.

<p align="center">
  <img src="Figures/fig5_splice_joint_detail.jpeg" width="700"><br>
  <em>Fig. 5 — Spar Splice Joints: Bolted Doubler Zones and Taper Transitions.</em>
</p>

**Ribs:** 27 stations across the half-span. Ribs don't carry spanwise bending; that's the spars' job. The role of the ribs is maintaining airfoil shape, transferring local skin/fuel-pressure loads into the spars, and stabilizing the skin and spar webs against local buckling by limiting unsupported panel length. Lightening pockets keep a 30 mm minimum material margin around the full perimeter and a minimum 30 mm corner fillet (larger radii used where local geometry allows). Sealed (unpocketed) boundary ribs sit at 3.0 m, 3.5 m, 4.0 m, 12.2 m, 12.5 m, and 12.87 m.

<p align="center">
  <img src="Figures/fig6_rib_array.png" width="700"><br>
  <em>Fig. 6 — Full 27-Station Rib Layout.</em>
</p>

The root rib (0.050 m) is deliberately excluded from the sealed-rib set shown below. Since the main fuel tank is integral to the center-section and continuous across the aircraft centerline, so the root rib isn't a tank-end boundary at all. It functions instead as a load-introduction and shape-retaining member at the wing-to-fuselage interface.

<p align="center">
  <img src="Figures/fig7_sealed_ribs_fuel_tanks.png" width="700"><br>
  <em>Fig. 7 — Full-Span Assembly with the OML Hidden, Showcasing the Solid Sealed Boundary Ribs that Separate the Root Fuel Cell, Dry Bay, and Auxiliary Fuel Cell.</em>
</p>

<p align="center">
  <img src="Figures/fig8_lightening_pocket_layout.png" width="700"><br>
  <em>Fig. 8 — Representative Lightening Pocket Layout: Perimeter Margin and Corner Fillets Across Multiple Rib Bays.</em>
</p>

**Outer Mold Line:** Lofted via GSD guide curves between a NACA 23015 root and NACA 23012 tip airfoil, generating both OML and IML surfaces referenced by the spar and rib geometry.

## Repository Structure

```
├── README.md
├── Report/
│   └── CASA CN-235 Wing Box - Design Report.pdf   # Full derivation, all figures, references
├── Figures/                                        # Key figures, embedded above
├── Airfoils/
│   ├── Airfoil Coordinates - NACA 23015 (Root).xls
│   └── Airfoil Coordinates - NACA 23012 (Tip).xls
└── CAD/                                            # Flat — See note below
    ├── CASA CN-235 Wing Box Assembly.CATProduct    # Top-level assembly
    ├── Spars.CATPart / Spars Splices.CATPart / Spars-Splices Assembly.CATProduct
    ├── Ribs.CATPart
    ├── Wing OML.CATPart
    ├── Symmetry of */ *                            # Mirrored half-span counterparts
    └── ISO 4014 / ISO 4032 fastener instances       # Per-joint bolt/nut placements
```

**Note on the `CAD/` folder:** All CATParts and CATProducts are kept flat in one directory, matching their arrangement on disk. CATIA assemblies store links to child parts by file path. Splitting them into subfolders after the fact would break those links the next time the assembly is opened.

## Status

Structural sizing (spars, splices, ribs) is complete against the load basis above. FEA validation — starting with the spars, then extending to splices and ribs, and possibly a full GFEM — is in progress and will be added to this repository as a separate analysis stage once complete.

## License

© 2026 M. Mushaf Khan. All rights reserved. This work is shared for portfolio and evaluation purposes only. Reproduction, redistribution, or reuse without permission is not authorized.