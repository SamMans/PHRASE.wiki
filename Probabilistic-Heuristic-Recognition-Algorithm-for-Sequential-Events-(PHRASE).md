# Overview
Robust gait phase recognition is essential for gait analysis, biomechanical monitoring, and human-centered robotics. A significant gap persists between computational methods and field deployment spanning generalizability, computational budget, hardware optimization, and integration with robotic frameworks. This repository presents software for a reproducible wearable system that bridges this gap by combining robust, real-time recognition with minimal modalities. The proposed probabilistic heuristic recognition algorithm for sequential events (PHRASE) leverages statistical modeling and artificial neural networks (ANN) to achieve robust low-latency detection. The method is validated against benchmarks on 31 participants with diverse biometrics, sensor models, and physical conditions during multi-scenario level-ground walking, outperforming 5 state-of-the-art deep learning benchmarks. PHRASE demonstrates strong generalization, achieving an accuracy of $95.00\pm3.78\%$ specifically across diverse unseen subjects, conditions, and experimental setups combined. The accuracy improvement over the best-performing benchmark has a 95\% confidence interval of $[1.90,\,6.51]$. The hardware interface is built around a main computing unit and two IMUs attached to the user’s shanks. Optionally, microcontrollers can read data from the IMUs and forward messages to the main unit via ROSSerial or any serial-based protocol. Alternatively, the user may connect the sensors directly to the main computing unit; however, the sampling rate of the sensory data must remain above approximately 220 Hz to ensure reliable predictions. The authors integrated the PHRASE code as a library into a lightweight ROS package. This package runs a ROS subscriber that receives wireless ROSSerial messages from two ESP8266/ESP32 microcontrollers, synchronizes the incoming readings, calls the PHRASE library functions to process the synchronized inputs, and publishes the resulting predictions as a ROS message. If commercial sensors are to be used, the author recommends applying a moving average filter as detailed in the methods section below. (Exact details are provided in the published paper: https://www.sciencedirect.com/science/article/pii/S1568494626004539

<img width="500" height="350" alt="Graphical Abstract" src="https://github.com/user-attachments/assets/c044b25e-4d3b-4d7d-b25a-f193bb2ddd27" />

# Computational Method
The synchronized IMU samples are segmented into windows of width \( n \), forming a cumulative signal by queuing past and new data. This signal is filtered using a fourth-order Butterworth low-pass filter with a 10 Hz cutoff to confine the frequency spectrum to gait dynamics and reduce noise. Seven types of critical points are identified heuristically from gyroscope channels (see figure below). The proposed method later refines heuristic points by retaining only those which split the gait into a highly probable trajectory of phase transitions. 

<img width="500" height="200" alt="preheuristics_Layer 1" src="https://github.com/user-attachments/assets/2baad3ea-2359-4dd9-ac5a-1a3e3f6d8212" />


Per run, time-domain features are extracted from the latest \( n \) samples including mean, median, standard deviation, minimum, maximum, initial value, final value, mean absolute value, and waveform length. An artificial neural network, with weights \( \mathbf{W} \), estimates the likelihood of the most recent window belonging to a specific segment based on these features.

ANN hyperparameters are optimized via grid search, selecting a single hidden layer with 100 \( \tanh \)-activated neurons and a Softmax output layer. Training labels are one-hot encoded and cross-entropy loss is minimized over 250 epochs using line search optimization method.

For anchor types 1 and 4, priors are derived from training set true positive rates (>99\%), as heuristics consistently identify these points. Similarly, types 3 and 7 exhibit high priors due to their uniquely identifiable negative gyroscope peaks, which rarely fall outside the allowable threshold; their priors are likewise based on true positive rates.

# System Hardware for Online Experiments
Data acquisition is performed using two wearable IMUs attached to the mid-shanks of the user. The shank's distinctive angular velocity pattern enables reliable detection as suggested by biomechanical studies. Each IMU captures motion data through two accelerometer channels (forward and upward directions) and one gyroscope channel (about the rotational axis), which are later grouped into windows as illustrated in the figure below. Windows are queued, forming a signal that expands at a rate of $n$ samples per algorithm execution. Critical points in the growing signal are identified, which are grouped into feasible trajectories. A Bayesian framework fuses prior knowledge of biomechanical behavior with local pattern recognition to estimate the posterior of each trajectory. The highest probability score determines the current phase.

<img width="500" height="400" alt="project layout_Layer 1" src="https://github.com/user-attachments/assets/3d6c0cb1-2b4c-4f72-a059-1052280e7789" />

In the original work, the main unit for high-level processing on which the PHRASE code is deployed is a Jetson Xavier microcomputer, equipped with a WiFi dongle for remote desktop access and ROSserial-based communication (check: https://github.com/agnunez/espros). ROSserial encapsulates sensor messages and transmits them over WiFi. The protocol enables seamless integration of the low-level modules into the ROS ecosystem, allowing exchange of real-time sensor data as shown in the figure below.

<img width="500" height="400" alt="physical layer_Layer 1" src="https://github.com/user-attachments/assets/c61317e8-8852-407c-b905-a1cc6e2eb31f" />


Each IMU unit's data register is accessed via the Inter-Integrated Circuit (I2C) protocol using an ESP8266 microcontroller, powered by an onboard battery. Each packet consists of three 16-bit integers representing the x-axis accelerometer, z-axis accelerometer, and y-axis gyroscope readings. These readings are combined into a single 16-bit integer array and transmitted to the main processing unit over WiFi.  

The phase prediction pipeline receives the right and left IMU data streams through two low-level IMU topics (see the figure below). Samples are published to these topics at a rate of 250 Hz. A dedicated node synchronizes the data stream, converting the original 16-bit digital sensor data into floating-point format. Synchronization is achieved by linearly interpolating the left IMU data to match the right IMU's feed rate. The sensory data are then published as a unified Float message topic. The Bayesian inference node subscribes to the synchronized topic to process incoming data and publish an 8-bit output phase prediction message.

<img width="467" height="424" alt="software layer_Layer 1" src="https://github.com/user-attachments/assets/ae05cd9f-8cb2-4170-b044-f811b578d884" />

For remaining types, confusion frequently occurs outside the safe range. To ensure robustness, false positives in newly acquired windows—where the ANN's output may be insufficiently confident—are rejected. A prior Gaussian distribution is computed from temporally normalized segments, anchored by critical points. Type 1 anchors type 5; type 4 anchors types 2 and 6. Types 1 and 4 were chosen as anchors due to their minimal false positives, with validity confirmed by posterior probabilities exceeding a threshold. After temporal normalization, each segment is standardized using training set statistics. Principal component analysis (PCA) then projects the data onto a lower-dimensional orthogonal subspace retaining 99\% of the variance. The prior is derived from the probability density function of these reduced features:

$$
P(\mathbf{x} \mid \mathcal{T}) = \frac{1}{\sqrt{(2\pi)^k |\mathbf{\Sigma}_\mathcal{T}|}} \exp\left( -\frac{1}{2} (\mathbf{x} - \boldsymbol{\mu}_\mathcal{T})^T \mathbf{\Sigma}_\mathcal{T}^{-1} (\mathbf{x} - \boldsymbol{\mu}_\mathcal{T}) \right)
$$

$$
P(\mathbf{x} \mid \mathcal{F}) = \frac{1}{\sqrt{(2\pi)^k |\mathbf{\Sigma}_\mathcal{F}|}} \exp\left( -\frac{1}{2} (\mathbf{x} - \boldsymbol{\mu}_\mathcal{F})^T \mathbf{\Sigma}_\mathcal{F}^{-1} (\mathbf{x} - \boldsymbol{\mu}_\mathcal{F}) \right)
$$

Here, $P(\mathbf{x} \mid \mathcal{T})$ and $P(\mathbf{x} \mid \mathcal{F})$ are the prior likelihoods given true and false transitions, respectively, $\boldsymbol{\mu_\mathcal{T}}$ and $\mathbf{\Sigma_\mathcal{T}}$ represent the mean and covariance of the Gaussian distribution for true PCA features, while $\boldsymbol{\mu_\mathcal{F}}$ and $\mathbf{\Sigma_\mathcal{F}}$ correspond to false critical points. $\mathbf{x}$ is the PCA-generated feature vector, and $k$ represents the dimensionality of $\mathbf{x}$.

Trajectories are generated by creating lists of all potential consecutive candidates, sorted in the correct phase order. The posterior probability of the $i$th trajectory of critical points $T_i$ being true $P(T_i)$ is defined as the probability of its $N$ heuristic candidates $q_{1 \rightarrow N}$ being true and $M$ other candidates $s_{1 \rightarrow M}$ false given prior features $X_{q_{1 \rightarrow N}}$ and $X_{s_{1 \rightarrow M}}$, prior distribution $\Phi$, ANN weights $\texttt{W}$ and local window time domain features $X_\mathbf{\mathcal{C}}$.

$$
P(T_i) = P(\{q_{1 \rightarrow N}=\top : q_{1 \rightarrow N} \subseteq T_i \},\{s_{1 \rightarrow M}=\bot \\ : s_{1 \rightarrow M}
\nsubseteq T_i \}|X_{q_{1 \rightarrow N}}, X_{s_{1 \rightarrow M}}, X_\mathbf{\mathcal{C}}, \texttt{W}, \Phi)
$$

Using Bayes rule, with the normalizing term $\eta$ and eliminating irrelevant dependencies gives:

$$
P(T_i)\cdot \eta = P(X_{q_{1 \rightarrow N}}, X_{s_{1 \rightarrow M}}| \Phi, q_{1 \rightarrow N}=\top,\\s_{1 \rightarrow M}=\bot) \cdot P(q_{1 \rightarrow N}=\top,s_{1 \rightarrow M}=\bot|X_\mathbf{\mathcal{C}}, \texttt{W})
$$

Prior probability events are non-mutually exclusive; while trajectory likelihood measures how well window observations align with that trajectory, therefore:

$$
P(T_i)\cdot \eta = \prod_{k=1}^{N} P(X_{q_k}|\Phi, q_k=\top)\cdot \prod_{m=1}^{M} P(X_{s_m}|\Phi, s_m=\bot)\cdot \prod_{b=1}^{|\mathcal{C}|} B_b^{Type_b}
$$

where $B_b^{Type_b}$ is the probability of window $b$ belonging to a specific segment, generated by the ANN's Softmax layer, and $|\mathcal{C}|$ is the length of candidacy array (i.e., number of observation windows). Finally, the gait phase is determined using post-heuristic rules:

  \item The first right positive peak following a verified type 1 point marks the transition to LR.
  \item MST begins $1.4 \times n$ time units after a verified type 2 point.
  \item TS is defined as the first instant when 62\% of the peak value at a type 3 point is reached.
  \item The first left positive peak after a verified type 4 point signals the transition to PSW.
  \item SW begins $1.4 \times n$ time units after a verified type 5 point.


The cumulative signal is reset after a new anchor is detected with trajectory probability above a threshold, to avoid memory overload.
