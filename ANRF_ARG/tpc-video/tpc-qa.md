# DARC: TPC live interaction, Q&A prep

ANRF/ARG/2026/010258. Empowered TPC, 14 Dec 2026, virtual, 9:30 AM–2:00 PM window.
SG = Shibam Ghosh (PI), DS = Dhiman Saha (Co-PI).
Rule: SG answers first and hands over by name ("Dhiman will add the hardware side").
Keep each answer under 45 seconds. Stop at the number or the fact.

## Numbers to have on the tip of the tongue

| Item | Value |
|---|---|
| Total | Rs 2.07 crore (IITH 1.14 cr, IIT Bhilai 0.93 cr) |
| Personnel | 105.86 L (2 JRF→SRF + 2 RA-I, 48 months) |
| Equipment | 46.89 L, all in Year 1 (IITH 29.44 L, IIT Bhilai 17.45 L) |
| Overhead | 34.55 L (20%, as computed by the portal) |
| Consumables / travel / contingency | 10 L / 5 L / 5 L (travel and contingency at the ARG ceiling) |
| Year-wise | Y1 84.61 L, Y2 39.61 L, Y3 41.55 L, Y4 41.55 L |
| Duration | 48 months, 6 WPs, 8 milestones, M1–M4 by month 36 |
| Targets | ARADI (NSA), ChiLow, SCARF, QARMAv2 |
| Our prior attacks | QARMA (PAC, SG), ARADI 14/16 rounds (SG), SCARF (DS, ASIACRYPT 2024) |
| Joint papers | 4 since 2023: DiFA, BIZness, ToFA (TCHES 2025), zero-sum (DCC 2025) |

## A. Novelty and need

**1. Low-latency ciphers already exist (PRINCE, QARMA, SCARF). What is new here?** (SG)
Existing designs were each tuned for one use and checked mainly against classical attacks.
None was designed with the fault exposure of its own unrolled circuit as an input.
None was designed with its microarchitectural context as an input either.
We do both, and we jointly optimise distinguisher and key recovery instead of treating them separately.
DARC will be the first low-latency cipher designed from all three criteria, and the first from India.

**2. Why not just use AES?** (SG)
A round-based AES needs about ten clock cycles.
Unrolled AES fits in one cycle only at a much lower clock rate.
Pipelining raises throughput but not latency.
Memory encryption and pointer authentication sit on the CPU's critical path, so they need one cycle.

**3. Who will use DARC? Why an indigenous cipher?** (SG)
Today every low-latency cipher comes from Arm, NSA or European groups.
India has no design of its own and little independent evaluation of these ones.
DARC will be a public specification with reference software and hardware.
It will be benchmarked against PRINCEv2, QARMAv2 and ARADI, so any chip designer can evaluate it.
We do not promise industrial adoption; that needs later evaluation by stakeholders.

**4. How is this different from your earlier joint work?** (DS)
ToFA and DiFA attacked iterative ciphers such as GIFT.
Fully unrolled circuits are a different threat model: all rounds are in silicon at once.
Clock glitches work less well, but EM fault injection can target a region of the chip.
No one has systematically studied fault attacks on unrolled low-latency circuits.

## B. Feasibility (reviewers called it "ambitious")

**5. Four thrusts and a new cipher in 48 months. Is this realistic?** (SG, then DS)
Each thrust starts from a published result, not from zero.
We have already attacked three of the four target ciphers.
Our fault attacks were already validated on hardware in DS's lab.
SG co-designed QARMAv2 and ChiLow, two of the four targets.
DARC starts only in month 19, after the analysis results are in.
The fall-back is stated: publish the design criteria and a candidate specification.

**6. What if you find no new attack?** (SG)
A proven bound from the solver models is still a publishable security evaluation.
It also feeds the design thrust directly.
The proposal does not promise a break of every target.

**7. Do fault attacks work on unrolled circuits at all?** (DS)
Clock glitches are less effective because all rounds run in one cycle.
EMFI is spatially targeted, and the IIT Bhilai bench already has a ChipSHOUTER EMFI kit.
The first campaigns (months 19–24) need no new procurement.
The fault-analysis tool (D4) does not depend on the hardware result.

**8. ML cryptanalysis is fashionable. What if it adds nothing?** (SG)
The classical component of the hybrid framework stands alone.
ML is an add-on, not a dependency.

## C. Team and coordination

**9. How do two institutes work together day to day?** (DS)
IITH leads solver and ML cryptanalysis (WP1, WP2).
IIT Bhilai leads fault experiments and hardware (WP3).
Microarchitecture (WP4) and DARC (WP5) are joint.
There is a shared repository, a fortnightly joint meeting and two exchange visits per year.
The two RAs are the day-to-day integration points.

**10. The PI joined IITH in May 2026. Can he recruit and run this?** (SG)
Both groups have MTech and PhD students in the area.
RA positions can start with internal candidates.
SG ran this research line at Haifa and Inria; ARADI and QARMA attacks came from there.

## D. Budget

**11. Why is personnel more than half the budget?** (SG)
Five technical work packages run in parallel across two sites.
One JRF and one RA per site is the minimum.
The training outcome (2 PhDs, 2 postdocs) depends on these positions.
Rates are the portal's ANRF rates.

**12. Why is Year 1 twice the other years?** (SG)
All equipment (46.89 L) is bought in Year 1 so it is used for all four years.
Recurring costs are flat at about 40 L per year.

**13. Overlap with your other grants?** (DS for his, SG for SEED)
- SG SEED grant (IITH, 35 L): ZK-friendly primitives. No overlap.
- DS DASH (IBITF, IIT Bhilai share 75 L): CBDC protocols and hardware wallet. No overlap.
- DS NQM PIPETA (1.81 cr): fault attacks on post-quantum standards. Different primitives.
  The FIA bench it funded is reused here, which is why no injection instrument is requested.
- DS MATRICS (6.6 L): zero-sum distinguishers for hashes. Ends Jan 2027, before this starts.
- FinTeQ (MeitY) was completed in September 2026.

## E. Equipment

**14. Why a 22.5 L GPU? Why not cloud or the department's cards?** (SG)
It goes into an existing departmental workstation; no workstation is bought.
The 96 GB memory holds solver instances and neural models that do not fit on current cards.
It runs the GPU attack verification for four years; renting that much GPU time costs more.
Cloud credits (in consumables) are only for occasional large training runs.

**15. You already have CW305 FPGA targets. Why the CW310?** (DS)
The CW305 has 101K logic cells; the K410T on the CW310 has 407K, four times as many.
We must fit the unrolled design, a reference copy, fault-detection logic and DARC candidates together.
D5 and D9 both depend on it.

**16. You have a ChipSHOUTER. Why EM probes?** (DS)
ChipSHOUTER injects faults; it does not measure.
Finding the weak regions of an unrolled circuit needs spatially resolved EM measurement.
The Langer probes give 60–300 µm resolution.

**17. Why a Mac mini and a server?** (SG)
The Mac mini (1.2 L) is a deployed Arm platform with pointer authentication on.
The server (3.5 L, AMD EPYC with SME/SEV-SNP) is a memory-encryption test bed we fully control.
Cloud confidential VMs show only the guest's view, not the memory bus or hypervisor.

**18. Can laptops come from the institute?** (SG; decide beforehand)
They are for the JRF and RA at each site, used at the bench and during visits (4.4 L total).
Decide before the call whether to concede them if pushed.

## F. Deliverables and impact

**19. What will we see by month 36, for the 3+1 review?** (SG)
- M1 (month 12): first attack result submitted.
- M2 (month 24): fault tool released.
- M3 (month 24): constraint-model library v1 public.
- M4 (month 36): hybrid ML framework validated.
The hardware-validated fault attack (M5) is also due at month 36.

**20. Measurable targets?** (SG)
Better attacks on at least two of the four ciphers, verified on GPU.
A public model library and fault tool, where none exist for this family today.
The first hardware-validated fault attack on an unrolled low-latency cipher.
A DARC specification at latency and area comparable to PRINCEv2, QARMAv2 and ARADI.

**21. If you find a flaw in Arm or AMD hardware, what then?** (SG)
Coordinated disclosure with the vendor before publication.
SG has worked with Arm on QARMAv2 and the PAC analysis.

**22. Will DARC or the tools be patented?** (SG)
No. Ciphers earn trust through open scrutiny, so the specification will be public.
All tools and datasets are released with the papers.

## Before the call

- [ ] SG: get the meeting link and the exact slot from ANRF.
- [ ] SG: say "was PI of FinTeQ" if the team slide is discussed (it ended Sep 2026).
- [ ] Both: decide on question 18 (laptops).
- [ ] Both: keep the deck PDF open for screen share; backup slides follow Conclusion.
