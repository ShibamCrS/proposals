# TPC video: narration script

DARC, ANRF/ARG/2026/010258. Video due Fri 11 Dec 2026, hard limit 5:00.
Shibam Ghosh (SG) narrates slides 1–6, 8 and 10. Dhiman Saha (DS) narrates 7 and 9.

| # | Slide | Voice | Time | Words |
|---|-------|-------|------|-------|
| 1 | Title | SG | 0:12 | 29 |
| 2 | Why low-latency cryptography | SG | 0:32 | 74 |
| 3 | Applications | SG | 0:11 | 26 |
| 4 | Attack landscape | SG | 0:17 | 40 |
| 5 | Protecting data in use | SG | 0:22 | 52 |
| 6 | Team | SG | 0:39 | 90 |
| 7 | Objectives and deliverables | DS | 1:05 | 152 |
| 8 | Budget | SG | 0:27 | 64 |
| 9 | Equipment | DS | 0:36 | 83 |
| 10 | Conclusion | SG | 0:12 | 28 |
| | **Total** | | **4:33** | **638** |

Times are at 140 words a minute, before the pauses between slides. Shibam reads about 2:52 and Dhiman about 1:41.

---

## 1. Title (SG, 0:12)

Respected members of the committee, I am Shibam Ghosh from IIT Hyderabad.
With my co-PI, Dhiman Saha of IIT Bhilai, I present DARC: Design and Analysis of Rapid Cryptography.

## 2. Why low-latency cryptography (SG, 0:32)

Latency is the time from input to output of one encryption.
In hardware, it is the delay of the circuit's longest path.
Modern processors encrypt data on its way to memory, and they must finish within one clock cycle.
Ciphers such as QARMAv2, ARADI, SCARF and ChiLow were built for this.
But they are new and lightly analysed.
Their hardware exposes every round to faults.
And India has no such cipher of its own.

## 3. Applications (SG, 0:11)

Low-latency cryptography has three main uses.
These are memory encryption, code encryption and microarchitectural security.
The last covers pointer authentication, cache randomisation, secure boot and TrustZone.

## 4. Attack landscape (SG, 0:17)

These features exist because of attacks.
Cache attacks, Spectre and Meltdown leak secrets through the microarchitecture.
Fault attacks, shown in red, are just as serious.
CLKSCREW attacked TrustZone with clock glitches.
Plundervolt and VoltPillager attacked Intel SGX with voltage faults.

## 5. Protecting data in use (SG, 0:22)

Here is one example.
A memory encryption engine sits between the caches and RAM.
It uses a tweakable block cipher, with the memory address as the tweak.
Intel SGX and TDX, AMD SEV and Arm CCA all follow this design.
The cipher runs on every memory access, so it must be fast.

## 6. Team (SG, 0:39)

I work on low-latency design and cryptanalysis.
I co-designed QARMAv2 with Arm and ChiLow with ST.
I have attacked Arm's pointer authentication and NSA's ARADI.
I also co-authored the best attack on six-round AES.
Dhiman Saha works on fault attacks and hardware security.
He gave the first external attack on SCARF.
He leads the NQM-funded fault-injection lab at IIT Bhilai.
He was also PI of the MeitY FinTeQ project.
Together we have four papers since 2023, and every fault attack was validated on hardware.
Dhiman will now present the objectives.

## 7. Objectives and deliverables (DS, 1:05)

Thank you, Shibam.
The project has five objectives.
Objective one, led from IIT Hyderabad, is automated cryptanalysis.
It uses SAT and MILP models, GPU acceleration and machine learning.
The target is new attacks on at least two of the four ciphers.
Objective two, led from IIT Bhilai, is physical attacks on unrolled hardware.
We will release a fault-analysis tool and validate an attack on real hardware.
Objective three, a joint one, evaluates at least one deployed mechanism, such as pointer authentication.
All three feed objective four.
Their findings become design criteria for DARC, an indigenous low-latency cipher.
We will publish its specification and benchmark it against PRINCEv2, QARMAv2 and ARADI.
Objective five is training: two PhD students and two postdocs.
Other deliverables are a model library, a hybrid ML framework, hardening guidelines and countermeasures.
There are eight milestones over 48 months.
Four fall by month 36, in time for the three-plus-one review.

## 8. Budget (SG, 0:27)

The total budget is 2.07 crore rupees over four years.
IIT Hyderabad's share is 1.14 crore and IIT Bhilai's is 0.93 crore.
About half goes to people: one JRF and one research associate at each institute, for all 48 months.
Equipment is bought in year one, which makes it the largest year.
Travel and contingency stay within the ARG ceiling of five lakh each.

## 9. Equipment (DS, 0:36)

Equipment totals 46.9 lakh.
At IIT Hyderabad, the main item is a 96-gigabyte GPU for GPU attacks and machine learning.
An AMD EPYC server is the test bed for memory encryption.
A Mac mini is the target for Arm pointer authentication.
At IIT Bhilai, a larger FPGA board hosts the unrolled ciphers.
A near-field EM probe set finds the vulnerable regions of the circuit.
We do not ask for workstations, oscilloscopes or fault injectors.
Our NQM-funded lab already has them.
Back to Shibam.

## 10. Conclusion (SG, 0:12)

To conclude, DARC will analyse today's low-latency ciphers and then design India's own.
It will deliver new attacks, open tools and trained researchers across two IITs.
Thank you.

---

## Recording notes

- Record each voice against the slides on screen, for example with an OBS or Zoom screen recording, and join the two at the hand-overs after slides 6, 7 and 9.
- Read each slide's block and then pause briefly before changing slide. The pause hides the edit.
- If the recording runs past 4:45, cut the last sentence of slide 5 first, then "I also co-authored the best attack on six-round AES" on slide 6.
