# DARC: Full Speech for the Empowered TPC Video

---

**Slide 1: Title**

Respected committee members, I am Shibam Ghosh from IIT Hyderabad. I present DARC, Design and Analysis of Rapid Cryptography, a four-year proposal made jointly with my Co-PI, Dr. Dhiman Saha of IIT Bhilai.

**Slide 2: Why low-latency cryptography**

In this research, we study symmetric-key ciphers with efficient hardware implementations. Our key metric is latency: the time delay from input to output, which in hardware is the circuit's longest path.
We see three research gaps. First, these new designs have little third-party cryptanalysis and no tailored tools. Second, a fully unrolled circuit exposes every round to implementation attacks such as fault attacks. Third, India has no indigenous low-latency cipher built with all these threats in mind.

**Slide 3: Applications**

Such ciphers are needed wherever security sits on the critical path: memory encryption, code encryption, pointer authentication, cache randomisation, and other microarchitectural defences.

**Slide 4: Attack landscape**

These threats are practical. We have seen many of such important attacks in the literature. These attacks target various components, such as memory and caches. Fault attacks, shown in red, are equally serious: they have been used against Arm TrustZone and Intel SGX. We want cryptography designed against such attacks from the algorithm level.

**Slide 5: Protecting data in use**

Let's take memory encryption as an example. Here is a high-level overview of an SoC. A memory encryption engine sits between the cache and RAM. During write and read, it encrypts and decrypts data on the fly. This should add minimal latency for efficient memory access. This is the setting of Intel SGX and TDX, AMD SEV, and Arm CCA. Any extra latency slows every memory access.

**Slide 6: Team**

Our team covers both halves. I work on low-latency design and cryptanalysis. I co-designed QARMAv2 with Arm and ChiLow with STMicroelectronics. On the cryptanalysis side of low-latency ciphers, I have analysed Arm's pointer authentication and the US NSA's low-latency cipher ARADI, and co-authored the best attack on six-round AES.

Along with cryptanalysis, Dr. Saha works on fault attacks and hardware security. He leads the NQM-funded fault-injection lab, and is PI of the MeitY FinTeQ project. We have a long-standing collaboration, with four joint papers since 2023.

**Slide 7: Objectives and deliverables**

We have five objectives divided into multiple work packages.

The automated cryptanalysis objective, led from IITH, focuses on automated and machine-learning-based cryptanalysis, with emphasis on highly efficient GPU implementations of the attacks. The target is new attacks on at least two of the four target ciphers.
The physical attacks objective, led by Dr. Saha, focuses on fault attacks on unrolled hardware implementations. We will release a fault-analysis tool and validate an attack on real hardware.
The jointly led microarchitectural security objective evaluates deployed mechanisms to better understand their vulnerabilities.
These feed objective four: the indigenous cipher, with a public specification, benchmarked against international designs.

Finally, open-source tools, and training two PhD students and two postdocs.

Other deliverables are a model library, a hybrid ML framework, hardening guidelines and countermeasures. There are eight milestones over 48 months, four of them by month 36 for the three-plus-one review.

**Slide 8: Budget**

The budget is 2.07 crore rupees over four years: 1.14 crore at IIT Hyderabad and 0.93 crore at IIT Bhilai. About half is for research personnel over the 48 months.

**Slide 9: Equipment**

Equipment is 46.89 lakh, all in year one. We are asking for some equipment to expand our existing infrastructure: a large-memory GPU and a memory-encryption test bed at IIT Hyderabad, and a larger FPGA target and EM probes at IIT Bhilai. We are not asking for oscilloscopes or fault injectors, for example; the existing NQM-funded bench at Bhilai covers them.

**Slide 10: Conclusion**

To conclude: we will analyse today's low-latency ciphers, and then design India's own. Our targets are attacks on deployed ciphers, open-source tools, and trained people across two IITs. Thank you.
