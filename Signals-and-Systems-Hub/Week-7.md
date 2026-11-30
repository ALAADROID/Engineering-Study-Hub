# Week 7 — Discrete-Time Fourier Transform (DTFT)

### 1. DTFT Periodicity

The DTFT is periodic in frequency with a period of 2π:

X(e^(j(ω+2π))) = X(e^(jω))

- All frequency information repeats every 2π.
- We only need to study one period.
- Common intervals: −π ≤ ω ≤ π or 0 ≤ ω ≤ 2π.

### 2. Important Frequencies

- ω = 0: DC (constant signal).
- ω = π/2: one oscillation pattern.
- ω = π: highest DT frequency, alternating samples (−1)^n.
- ω = 2π: equivalent to ω = 0.

### 3. Frequency Equivalence

Frequencies separated by 2π are equivalent:

ω + 2πk ≡ ω

where k is any integer.

Example:
3π is equivalent to π.

### 4. Frequency Range

The primary DTFT frequency interval is:

−π ≤ ω ≤ π

The maximum distinct DT frequency is π rad/sample.
