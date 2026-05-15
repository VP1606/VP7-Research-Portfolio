# Research Portfolio: Premakantha Varun

Hello! My name is Varun, and I am a soon-to-be Graduate of BSc Computer Science, at the University of Manchester.

During my time, especially in my final year, my field has shifted and narrowed down from General Software Engineering into the more specialised realms of Machine Learning and AI Development, particularly from a R&D (Research and Development) standpoint.

This repository contains some of the academic papers I authored during my final year of BSc Computer Science at the University of Manchester (2025–2026), covering three modules:

1. **Dissertation (FYP): Neuromorphic Computing** - SNNs for Vehicle Detection, designed for ADAS.
2. **Cognitive Robotics: Developing a robot's object classification pipeline**, through the all-new SE-ResNet-56 on CIFAR-100.
3. **Mathematical Systems & Computation:** exploring various problems that CS faces when attempting to convert analytical methods into feasible numerical solutions, and how we can improve them.

---

## Final Year Project

### [DetectorNX: Evaluating Spiking Neural Networks for High-Definition Automotive Perception](DetectorNX-dissertation.pdf)

Legislation is pushing automotive manufacturers to adopt increasingly complex autonomous driving systems, on a trajectory that will ultimately require full, real-time spatial understanding of the surrounding environment. As a result, detection pipelines have grown substantially in complexity and compute demand, while vehicles remain subject to tight on-board power and thermal budgets. These trends suggest that scaling conventional dense DNNs on GPU-class accelerators is increasingly unsustainable, motivating ultra-efficient architectures such as spiking neural networks for tasks in resource-constrained environments.

We investigate the viability of spiking networks for automotive-grade perception, and measure the cost of the spiking paradigm against a continuous equivalent. We propose DetectorNX: a directly-trained spiking detector (DetectorNX-G3-SNN) designed around activation sparsity to minimise energy consumption while preserving detection accuracy, paired with a structurally equivalent continuous baseline (DetectorNX-G3-CNN) at identical parameter count, trained on the ETraM event-camera dataset to isolate the spiking mechanism as the sole variable. To the best of our knowledge, this is the first directly-trained SNN developed and evaluated on ETraM.

DetectorNX-G3-SNN achieves 94.9% mIoU parity and 91.3% mAP₅₀ parity against the continuous baseline, with 100% recall at IoU > 0.5. Per-frame theoretical energy consumption drops by 94.33%, scaling linearly with scene activity (R² = 0.7514). The SNN maintains 259.80 FPS on GPU hardware (8.6× the automotive real-time threshold) with superior confidence calibration in low-confidence regions.

This project establishes directly-trained SNNs as a viable route to energy-efficient automotive-grade vehicle detection, at a cost of only ~5% mIoU precision under strict architectural SNN–CNN parity. The 1-bit quantisation penalty underlying this gap acts as a scale-independent global ceiling, invalidating the initial scale-dependent hypothesis. Superior low-confidence calibration further positions the SNN as an implicit uncertainty sensor, safety-relevant for autonomous driving. DetectorNX thereby serves as an ETraM baseline, and proposes areas for future work to close the gap with published broader-class spiking detectors.

---

## Cognitive Robotics (COMP34212)

### [SE-ResNet-56: Squeeze-and-Excitation ResNet for Robotic Vision on CIFAR-100](SEResNet56-robotics.pdf)

This report investigates the key design choices involved in building a deep neural network for robotic visual perception, evaluated on CIFAR-100 — 50,000 training images across 100 fine-grained classes, chosen to reflect the data scarcity and classification difficulty a robot's vision system encounters in practice. SE-ResNet-56 is proposed: a three-stage residual network with 9 pre-activation residual blocks per stage and 64 base channels, augmented with Squeeze-and-Excitation channel attention. The model is trained using MixUp augmentation, label smoothing, AdamW with cosine annealing, and achieves 74.3% top-1 / 92.0% top-5 accuracy — outperforming ViT (55%) and ResNet-50-V2 (67%) baselines. A seven-axis univariate hyperparameter ablation identifies channel width as the dominant capacity factor (+12.6% from 16 to 64 base channels) and MixUp as the most impactful regulariser (+2.2% over no augmentation), with depth showing a non-monotonic response that peaks at 9 blocks per stage and degrades beyond that, confirming that architectural over-saturation rather than vanishing gradients is the limiting factor at this data scale.

---

## Mathematical Systems and Computation (COMP36212)

### [Gradient-Based Optimisation](mathematical_systems_computation/Learning-Optimisation.pdf)

This report implements and analyses gradient-based optimisation for training a multi-layer perceptron (MLP) on MNIST. Part I implements batch Stochastic Gradient Descent (SGD) and verifies correctness by matching analytical parameter updates to floating-point precision and independently validating gradients against central-difference finite-difference estimates (mean absolute error 9.77 × 10⁻¹²). The batch SGD implementation converges from random-baseline accuracy to 98.0% test accuracy, modestly exceeding LeCun et al.'s published fully-connected baseline. Part II extends the optimiser with convergence-control mechanisms — linear learning-rate decay and momentum — and conducts a 3×3 hyperparameter sweep over batch size m ∈ {1, 10, 100} and learning rate η ∈ {0.1, 0.01, 0.001}. The sweep confirms the Robbins–Monro prediction: per-sample step size η/m governs convergence dynamics, with five configurations spanning η/m ∈ [10⁻³, 10⁻²] all converging to within a 0.29 percentage point accuracy band.

### [Solving the 1D Heat Conductance Equation via Finite Difference Methods](mathematical_systems_computation/Solving-PDE-Numerical.pdf)

This report numerically solves the one-dimensional heat conductance equation for a solid aluminium bar (thermal diffusivity κ = 0.835 cm²s⁻¹, length L = 100 cm) initially at 500°C with Dirichlet boundary conditions fixed at 0°C. Part I derives and implements an explicit forward-time central-space (FTCS) finite difference scheme, analyses stability through the mesh Fourier number r = κΔt/Δx² ≤ 0.5, and empirically confirms first-order temporal and second-order spatial convergence — the base-case error of −4.17% decomposes as approximately 85% temporal and 15% spatial contribution. Part II replaces the explicit scheme with the implicit Crank-Nicholson method, which evaluates spatial differences at the midpoint between time levels and is unconditionally stable and second-order accurate in both space and time, reducing the per-timestep update to solving a tridiagonal linear system.

### [Testing and Applications of Stochastic Rounding](mathematical_systems_computation/Stochastic-Rounding.pdf)

This report implements and analyses stochastic rounding (SR) in software, simulating the non-deterministic rounding mode in binary32 arithmetic. Unlike the IEEE 754 default round-to-nearest, SR rounds a value probabilistically to one of its two neighbouring floating-point values with probability proportional to proximity, producing an unbiased rounding error that cancels over repeated operations. Part I implements SR via binary manipulation, validates it against a reference implementation over 5 million trials on π and 1/3, and confirms that observed rounding probabilities match the theoretical values. Part II investigates floating-point stagnation in the harmonic series ∑ᵢ 1/i over 500 million iterations, comparing basic binary32 recursive summation (which stagnates early), stochastically-rounded binary32, Kahan compensated summation, and a binary64 reference. Part III applies SR to an additional algorithm to evaluate its broader numerical benefit across different computational contexts.
