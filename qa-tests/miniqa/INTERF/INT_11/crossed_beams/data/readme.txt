-------------------------------------------------------------------
From : PEITRA
-------------------------------------------------------------------
Description : Two clamped beams crossing at 90 deg, pressed together
              through /INTER/TYPE11 (edge-to-edge beam contact).
              Quasi-static, checked against a closed form.
-------------------------------------------------------------------
Last model update : 2026/10/27
-------------------------------------------------------------------
Modifications:

2026/10/27 : first version, input format 2025
2026/12/21 : origin of the reference values and tolerances stated


-------------------------------------------------------------------

Model (units Mg, mm, s -> N, MPa)
---------------------------------
- Beam A along x, from (-25,0,0) to (25,0,0). Beam B along y, from
  (0,-25,h) to (0,25,h). 20 /BEAM (/PROP/BEAM) elements each, so that
  both beams have a node at the crossing point.
- Circular section d = 1.0 mm: A = pi d^2/4, I = pi d^4/64, J = 2 I.
  /MAT/ELAST E = 200000, nu = 0.3, rho = 7.85e-9.
- Initial surface gap g0 = 0.01 mm: h = d + g0 = 1.01.
- Beam A: both ends clamped. Beam B: both end nodes clamped in x, y and
  in rotation; z imposed = -(g0 + a) f(t), a = 0.1 mm, where f is a C2
  smooth ramp 0 -> 1 over 10 first-mode periods, then held for 6
  periods (first bending period of one clamped beam T1 = 5.56e-4 s).
  Mass-proportional /DAMP (damping ratio 0.5 at the first mode) removes
  the dynamic part. Kinetic energy at the end is below 1e-20 of the
  internal energy.
- Contact: one /INTER/TYPE11, line of beam A vs line of beam B,
  frictionless, Igap = 1, all other fields at their defaults.

Why /PART Thick is set
----------------------
With Igap = 1, TYPE11 gives each beam line a gap of Thick/2, where
Thick is the /PART thickness. If Thick = 0 it uses sqrt(Area)/2
instead (starter i11sti3.F, beam branch). For a circular section,
sqrt(A) = 0.886 d, so the contact distance between the centrelines
would be 11 % shorter than the physical d. In this model contact
would then never engage (0.124 mm to close > 0.11 mm travel): the
sections would overlap by 0.10 mm with no contact force. Here
Thick = d on both parts, so the contact distance between centrelines
is r + r = d.

Closed form
-----------
After first touch, each beam is a clamped-clamped beam with a central
point load F, centre deflection w = F L^3 / (192 E I). The two beams
deflect in series:
    F = 192 E I a / (2 L^3),  L = 50 mm, a = 0.1 mm
    F = 0.75398 N
Elastic energy at the end:
    U = F a / 2 = 0.037699 N.mm
Timoshenko shear adds 0.35 % to w (L/d = 50, kappa = 0.9).

Results of this deck (double precision, 1 thread)
--------------------------------------------------
    contact force (reactions at the beam A ends)   0.75292 N   (-0.14 %)
    beam B end reactions                           0.75201 N
    centreline distance at the crossing / d        0.999996
    IENERGY at the last printed cycle              0.037600    (-0.26 % vs U)
Reactions are written to the time-history file as cumulative impulses.
The force above is their time derivative over the last 30 % of the
hold. A run with an 80-element mesh, a 100-period ramp and light
damping gives the same force and energy to within 0.01 %.

ref.extract
-----------
The standard last-cycle quantities. IENERGY is the physical check:
without working contact it drops to about zero, and it also changes if
the contact distance is not d. CYCLE and TSTEP also change when the
contact is lost. In this deck with Thick = 0, the last printed time
step is 0.438E-06 s, set by a beam element. With Thick = d it is
0.213E-06 s, set by node 11. Run time is about 2 s on one thread.
Reference values in ref.extract: run with the Windows Intel binaries
built on Oct 11 2026 (CommitID: User Build), double precision,
1 thread. Tolerances: the runner defaults (no TOL_ key in
test_files.json).
