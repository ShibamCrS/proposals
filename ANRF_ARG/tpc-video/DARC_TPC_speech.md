# DARC: Full Speech for the Empowered TPC Video

---

**Slide 1: Title**

Respected commitee members, I am Shibam Ghosh from IIT Hyderabad. I present DARC, Design and Analysis of Rapid Cryptography, a four-year proposal made jointly with my Co-PI, Dr. Dhiman Saha of IIT Bhilai.

**Slide 2: Why low-latency cryptography**

In this research, we study symmetric-key ciphers with efficient hardware implementation. Our key metric is latency: the time delay from input to output, which in hardware is the circuit's longest path. 
We see three gaps. First, these new designs have little third-party cryptanalysis and no tailored tools. Second, a fully unrolled circuit exposes to implementation attacks such as faults. Third, India has no indigenous low-latency cipher built with all these threats in mind.

**Slide 3: Applications**

Such ciphers are needed wherever security sits on the critical path: memory encryption, code encryption, pointer authentication, cache randomisation, and other microarchitectural defences.

**Slide 4: Attack landscape**

These threats are practical. We have seen many such importnat attacks in the literature. These attacks target various components such as memory, cache etc. We want cryptography designed against such attacks from the algorithm level.

**Slide 5: Protecting data in use**

Let's take memory encryption example. Here is an high level overview of SoC.  There is a memory encryption enghine sits between cache and RAM. During write and read, it encrypts and decrypts data on the fly. This should add minimal latency for efficient memory access. This is the setting of Intel SGX and TDX, AMD SEV, and Arm CCA. Any extra latency slows every memory access.

**Slide 6: Team**

Our team covers both halves. I work on low-latency design and cryptanalysis. I co-designed QARMAv2 with Arm and ChiLow with ST microelectronics. On the cryptanalysis side of low-latency ciphers, I have analysed Arm's pointer authentication and US NSA's low -latency cipher ARADI, along with proposed the best attack on six-round AES.

Dr. Saha along with cryptaanlysis, works on fault attacks and hardware security. He leads the NQM-funded fault-injection lab, and is PI of the MeitY FinTeQ project. We have long time collaborations and four joint papers since 2023.

**Slide 7: Objectives and deliverables**

We have five objectives divided into multiple work packages.

The automated cryptanalysis, led from IITH side focuses on automated and machine learning based cryptanalysis and emphasis on highly efficient GPU implementation of the attacks, with new attacks on at least two of four target ciphers. 
The physical attacks, led by Dr. Saha focuses on fault attacks on the unrolled hardware implementation.
The jointly led microarchitectural security focuses on evaluating various deployed mechanism to better understand the vulnerabilities.
These feed objective four: the indigenous cipher, with a public specification, benchmarked against international designs.

Finally open-source tools, and training two PhD students and two postdocs.

**Slide 8: Budget**

The budget is 2.07 crore rupees over four years. About half is to spend on research personal for 48 months. 

**Slide 9: Equipment**

Equipment is 46.89 lakh, all in year one. We are asking some equipments to expand our already exiting infrastructure. We are not asking, for example, oscilloscopes or fault injectors, the existing NQM-funded bench at Bhilai covers them.

**Slide 10: Conclusion**

To conclude: we will analyse today's low-latency ciphers, and then design India's own. You target attacks on deployed ciphers, open source tools, and trained people across two IITs. Thank you.
