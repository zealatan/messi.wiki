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


***
* Acceleration
*1.  CPU AFFINITY
 Throughput vs # CPU

* TDD
* Metadata streaming
  #Samples vs Total Latency

* Software Pipelining

***
1. 3.2 Time and Frequency Synchronization
* 🔸 Problem Context:
In mmWave systems, high carrier frequency and narrow beams make synchronization critical.

Clock offsets, phase noise, and Doppler shifts are amplified at mmWave frequencies.

* 🔸 AI-Based Solutions:
Supervised learning: Train models on labeled signal samples to detect timing/frequency offsets.

Reinforcement learning: Adaptively learn synchronization parameters in real-time scenarios.

Neural networks: Autoencoders or RNNs to learn temporal features for synchronization tasks.

* 🔸 Key Benefits:
Reduced synchronization time.

More resilient to hardware impairments and channel variations.

Capable of operating in low-SNR and high-mobility environments.

* 🔸 Example Approaches:
Using LSTM networks for time offset prediction.

CNNs for spectral feature extraction and frequency correction.

Draft for 3.2 Time and Frequency Synchronization
3.2 Time and Frequency Synchronization
Time and frequency synchronization in mmWave OFDM systems is particularly challenging due to high carrier frequencies, wide bandwidths, and sensitivity to phase noise and Doppler effects. Traditional synchronization methods—such as Schmidl-Cox or Maximum Likelihood estimators—often fall short in dynamic or low-SNR environments typical of mmWave channels.

To address these limitations, we integrate AI-driven synchronization algorithms into our GNU Radio-based SDR pipeline. Specifically, a lightweight convolutional neural network (CNN) is trained to estimate timing and frequency offsets directly from received OFDM symbols. The model is deployed within a GNU Radio flowgraph, where it processes preamble segments and feeds correction parameters to the baseband processing block.

This AI-enhanced synchronization mechanism offers improved robustness in high-mobility and multipath-rich environments, enabling faster acquisition and tighter phase tracking. Unlike traditional methods, the AI module learns to generalize across channel conditions, making it suitable for adaptive real-time communication in mmWave scenarios.

***
1. Parallel Computing for PHY Acceleration
* 🔸 Problem Context:
AI models (e.g., deep nets) require significant computation.

SDR platforms need real-time performance, especially at mmWave frequencies.

* 🔸 Solution: Parallel Computing
GPU acceleration: Real-time inference for AI models (e.g., beamforming, modulation classification).

FPGA-based AI inference: Low-latency, energy-efficient execution of trained models.

Multi-core processing: Split PHY tasks and AI computation across cores.

* 🔸 AI/SDR Integration:
Running AI modules alongside SDR processing pipelines using frameworks like GNU Radio with CUDA.

Edge computing: Offloading heavy AI tasks from SDR to nearby edge servers.

* 🔸 Benefits:
Real-time AI decision-making.

Flexibility to reconfigure AI models during runtime.

Scalable for multi-user and massive MIMO deployments.


Updated Draft for 3.3 Parallel Computing for PHY Acceleration
3.3 Parallel Computing for PHY Acceleration
Real-time processing of AI-enhanced physical layer tasks in mmWave OFDM SDR systems places significant demands on computational resources. To address this, we leverage a high-performance multi-core CPU architecture consisting of 64 processing cores, enabling fine-grained parallelism across the entire PHY stack within our GNU Radio-based system.

GNU Radio inherently supports a stream-based software pipeline architecture, where signal processing blocks operate on streaming data and are scheduled concurrently. This architecture is well-suited for multi-core systems, as GNU Radio utilizes thread-per-block parallelism, assigning blocks to different CPU cores where possible. This allows simultaneous execution of baseband processing tasks such as FFT/IFFT, filtering, synchronization, and demodulation.

Our system capitalizes on this by structuring the GNU Radio flowgraph to distribute computational load efficiently. For example, AI-based modules for channel estimation and synchronization are embedded as custom Python/C++ blocks, which process buffered signal chunks in parallel with other pipeline components. Inter-block communication is handled using GNU Radio’s scheduler and circular buffers, allowing high-throughput, low-latency operation.

This multi-threaded execution model avoids bottlenecks and ensures that AI models—implemented using lightweight PyTorch inference—do not become a performance constraint. Additionally, the software pipeline's modular nature allows for dynamic reconfiguration and insertion of learning-based modules without disrupting the core signal chain.

By utilizing multi-core CPUs and GNU Radio’s inherent parallelism, our architecture offers a flexible, scalable, and efficient approach to PHY-layer acceleration, making it highly suitable for adaptive mmWave OFDM systems in real-world deployments.