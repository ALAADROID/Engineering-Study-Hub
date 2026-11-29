# Continuous-Time Fourier Transform (CTFT)

### 1. Fourier Transform Pair

**Analysis (Time → Frequency):**

X(ω) = ∫₋∞^∞ x(t)e^(−jωt) dt

**Synthesis (Frequency → Time):**

x(t) = (1/2π) ∫₋∞^∞ X(ω)e^(jωt) dω

- ω: angular frequency (rad/s).
- j: imaginary unit, j² = −1.

### 2. Fourier Series vs. Fourier Transform

- Fourier Series: periodic signals, discrete harmonics.
- Fourier Transform: periodic or aperiodic signals, continuous frequency spectrum.

### 3. Convolution Theorem

x(t) * h(t) ↔ X(ω)H(ω)

Convolution in time becomes multiplication in frequency.

### 4. Standard Transform Pair

e^(−at)u(t) ↔ 1/(a + jω), a > 0
