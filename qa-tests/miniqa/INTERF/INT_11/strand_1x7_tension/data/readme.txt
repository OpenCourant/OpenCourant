-------------------------------------------------------------------
From : PEITRA
-------------------------------------------------------------------
Description : 1x7 wire strand (straight core + 6 helical wires,
              /BEAM elements) pulled in tension with its end free to
              twist. All contacts are carried by a single
              /INTER/TYPE11 self-contact interface.
-------------------------------------------------------------------
Last model update : 2026/10/27
-------------------------------------------------------------------
Modifications:

2026/10/27 : first version, input format 2025
2026/12/21 : origin of the reference values and tolerances stated


-------------------------------------------------------------------

Geometry and material
---------------------
The geometry is the one tabulated by Erdonmez and Imrak for their
comparison with the Utting and Jones tests:
  C. Erdonmez, C. E. Imrak, "Modeling and numerical analysis of the
  wire strand", Journal of Naval Science and Engineering 5(1),
  2009, pp. 30-38, Table 1, citing W.S. Utting, N. Jones, "The
  response of wire rope strands to axial tensile loads: Part I",
  Int. J. Mech. Sci. 29(9), 1987, pp. 605-619.
Values used from that table:
    centre wire diameter    3.94 mm
    outer wire diameter     3.73 mm
    pitch length            115 mm  (helix angle 78.2 deg)
    E = 188000 MPa, nu = 0.3
Density 7.85e-9 Mg/mm^3 (steel; not given in the table).
Differences from the source: frictionless contact (source mu =
0.115), elastic only (the source also gives plastic data), length
1 pitch (source strand length 116.92 mm), helix nodes at 3.868 mm
(see below).

Model (units Mg, mm, s -> N, MPa)
---------------------------------
- Length = 1 pitch (115 mm). 24 /BEAM elements per pitch on every wire
  (/PROP/BEAM, circular sections). One part per wire. /PART Thick =
  wire diameter, so that TYPE11 (Igap = 1) uses the true radius on
  each line (if Thick = 0 it would use sqrt(Area)/2).
- Outer wires: right-hand helices, phases 60 deg apart. The nominal
  helix radius is (3.94 + 3.73)/2 = 3.835 mm (outer wires touching the
  core). The beams are straight chords, and a chord sits at
  r cos(dtheta/2) from the axis. The nodes are therefore placed at
  3.835 / cos(7.5 deg) = 3.868 mm, so that the chord mid-points touch
  the core exactly at t = 0. With the nodes on the nominal radius, the
  chords would start 0.86 % inside the contact distance, and TYPE11
  (default Inacti) would push them out in the first cycles, with a
  large energy error. Adjacent outer wires start 1.1 % clear of each
  other.
- End 1: the 7 end nodes are in a /RBODY whose main node is fully
  clamped. End 2: /RBODY, main node with y and rotations x, y fixed,
  z imposed to an axial strain of 0.005 (0.575 mm). x and the twist
  rotation z are free.
- Loading: C2 smooth ramp over 4 ms, then a 2 ms hold. Mass-
  proportional /DAMP, alpha = 2000 1/s.
- Contact: one /INTER/TYPE11 with the same /LINE (all 7 wires) as
  secondary and main, frictionless, Igap = 1, other fields default.

What it checks
--------------
Contact under a load that must create it. When a strand with free
twist is pulled, the helical wires tighten onto the core. Without
contact they sink into it. With the interface removed (same deck), the
outer wires end at 0.69 of the contact distance from the core, the
axial force is 17.0 kN and the end barely twists. With TYPE11, the
contact closes and holds.

Results of this deck (double precision, 1 thread)
--------------------------------------------------
    axial force (/TH/RBODY end 2)                   46.34 kN
    end twist (/TH/RBODY RZ)                        -0.2846 rad
    min centreline distance / (r_i + r_j), from final nodes:
        outer-core (point to polyline)              1.0073
        outer-core (segment to segment)             0.99956
        outer-outer (segment to segment)            1.0119
    energy error at the end                         -0.2 %
/TH/RBODY F is a cumulative impulse. The force above is its time
derivative over the last 30 % of the hold. A run 4 times slower
(16 ms ramp, 8 ms hold) gives the same force, twist and distances to
within 1e-5.

ref.extract
-----------
The standard last-cycle quantities. IENERGY and EXTWORK carry the
check. With the interface removed, IENERGY falls by 64 %; with Thick
left at 0 it also falls well below the reference. CYCLE and TIME
change in both cases.
Run time is about 1.5 s on one thread.
Reference values in ref.extract: run with the Windows Intel binaries
built on Oct 11 2026 (CommitID: User Build), double precision,
1 thread. Tolerances: the runner defaults (no TOL_ key in
test_files.json).
No published result is compared. The source table gives the inputs
only. The physical check is the control run without contact (see
What it checks).
