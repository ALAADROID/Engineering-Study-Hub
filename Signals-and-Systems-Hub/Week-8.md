# Week 8 – Sampling

## 1. Sampling
Sampling is the process of taking values from a continuous-time signal at regular time intervals.

- Continuous-time signal: x(t)
- Discrete-time signal: x[n]
- Sample: A value taken at a specific time.

## 2. Important Terms

- T: Sampling period (time between samples).
- fs: Sampling frequency (samples per second).
- ωs: Sampling angular frequency (rad/s).

Formulas:

**fₛ = 1 / T**

**ωₛ = 2π fₛ = 2π / T**



## 3. ADC and DAC

- ADC: Converts an analog signal into digital samples.
- DAC: Converts digital samples back into an analog signal.

## 4. Sampling System

Sense → Sample → Process → Reconstruct

---

## 4. Impulse-Train Sampling
An impulse train is a mathematical model used to represent sampling.

p(t) = ∑ (n = -∞ to ∞) δ(t - nT)

The sampled signal is:

xₚ(t) = x(t)p(t)

Using the sifting property:

xₚ(t) = ∑ (n = -∞ to ∞) x(nT)δ(t - nT)

## 5. CT and DT Representations
* **CT impulse view:** xₚ(t), used for mathematical analysis.
* **DT sequence view:** x[n], used by computers.

Their relationship:

x[n] = x(nT)

Both representations carry the same information.

## 6. Sampling in the Frequency Domain
Sampling creates repeated copies of the original spectrum.

Xₚ(jω) = (1 / T) ∑ (k = -∞ to ∞) X(j(ω - kωₛ))

The frequency spacing between copies is:

ωₛ = 2π / T

These copies are called **Periodic Replicas**.
