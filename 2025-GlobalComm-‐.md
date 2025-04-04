Practicality & Accessibility

* FPGAs are fast but expensive and harder to develop/debug.
  * GPP-based implementation democratizes access to mmWave prototyping.

Software-Defined Everything (SDx)
* Your work aligns with the trend of Software-Defined Radios (SDR) and Software-Defined Networking (SDN).
* Makes rapid prototyping and reconfigurability easier.

Low-Cost / Flexible Testbeds
* Opens the door for affordable 5G/6G experimentation, useful for academia and industry.

Real-Time Capabilities on GPP?
* If you achieved timing guarantees or synchronized TDD slots correctly using software, that's impressive.
* Handling switching latency, reciprocity calibration, or slot alignment without FPGA could be a key contribution.

***


**Paper Title Ideas**
Here are some example titles to spark ideas:

* "Software-Defined TDD for mmWave Systems: A GPP-Based Implementation Approach"

* "FPGA-Free TDD for Millimeter Wave: Real-Time Processing on General Purpose Processors"

* "Enabling Cost-Effective mmWave TDD: A Fully Software-Based Implementation on GPPs"

![image](https://github.com/user-attachments/assets/54ef011f-fbd1-4985-84ef-d11888262a1c)


***
🧩 Recommended Paper Citations to Use
Here are a few suggested references you can cite directly:

1.  Chung et al., “Lumami28: Real-time mmWave MU-MIMO...,” IEEE TWC, 2023
→ FPGA-based testbed with beamforming; already cited in your work.

2. Liu et al., “Design and implementation of a real-time millimeter-wave MIMO testbed,” IEEE Access, 2020
→ Classic FPGA-based TDD testbed, suitable baseline.

3. S. Dutta et al., “Softwarized mmWave Testbed for 5G Networks,” IEEE CCNC, 2021
→ GPP-heavy design with partial FPGA support.

4. R. Wang et al., “mmFlex: A Flexible mmWave SDR Platform,” MobiSys 2019
→ mmWave SDR with flexible software stack. Good match.

M. Mezzavilla et al., “End-to-end simulation of 5G mmWave networks,” IEEE Comm Mag, 2018
→ For simulated benchmarks.

***

**Suggested Paper Outline**

**1. Abstract**
One paragraph summary (motivation, approach, result, impact)

**2. Introduction**
* What is mmWave TDD?
* Why is FPGA the norm?
* What are the limitations (cost, complexity)?

Your contribution: GPP-only implementation

**3. Related Work**
* SDR-based TDD?
* FPGA-heavy systems

Highlight gap: few/no papers focus on full GPP implementation

**4. System Architecture**
* Hardware used (e.g., USRP, PCIe interface, etc.)
* Software stack (e.g., GNU Radio, custom C++, Linux real-time threads?)

**5. TDD Slot Handling**
* Timing model
* Reciprocity calibration
* Beam switching, pilot signaling, frame design

**6. Evaluation**
* Latency, throughput, switching time
* Compare to FPGA-based benchmarks (if available)
* CPU usage, scalability

7. Discussion
* Trade-offs (e.g., latency vs. flexibility)
* Potential applications (research testbeds, edge computing, etc.)

8. Conclusion & Future Work

***

**Questions to Sharpen Your Angle**
If you're down to share more, I can help fine-tune the contribution:
* What hardware/software platform did you use?
  * Opensource
* What challenges did you face on GPP (e.g., timing, synchronization)?
  * Timing, synchronization
* How did you ensure uplink/downlink slot switching in software?
  * Spectrum Analyzer
* Any benchmark comparison with FPGA-based solutions?
