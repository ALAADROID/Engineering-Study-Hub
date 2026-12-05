# Week 7 — Discrete-Time Fourier Transform (DTFT)

## 1. DTFT Periodicity

The DTFT is periodic in frequency with a period of 2π:

X(e^(j(ω+2π))) = X(e^(jω))

- All frequency information repeats every 2π.
- We only need to study one period.
- Common intervals: −π ≤ ω ≤ π or 0 ≤ ω ≤ 2π.

## 2. Important Frequencies

- ω = 0: DC (constant signal).
- ω = π/2: one oscillation pattern.
- ω = π: highest DT frequency, alternating samples (−1)^n.
- ω = 2π: equivalent to ω = 0.

## 3. Frequency Equivalence

Frequencies separated by 2π are equivalent:

ω + 2πk ≡ ω

where k is any integer.

Example:
3π is equivalent to π.

## 4. Frequency Range

The primary DTFT frequency interval is:

−π ≤ ω ≤ π

The maximum distinct DT frequency is π rad/sample.


## 5. Standard DTFT Pairs

### Important Pairs

1. Unit impulse:
   δ[n] ↔ 1

2. Shifted impulse:
   δ[n − n₀] ↔ e^(−jωn₀)

3. Causal exponential (Pair 3):
   aⁿu[n] ↔ 1/(1 − ae^(−jω)), |a| < 1

## 6. DTFT Properties

**Time shifting:**

x[n − n₀] ↔ e^(−jωn₀) X(e^(jω))

A delay in time produces a phase shift in frequency.

**Frequency shifting:**

e^(jω₀n)x[n] ↔ X(e^(j(ω−ω₀)))

Multiplication by a complex exponential shifts the spectrum.

**Convolution:**

x[n] * h[n] ↔ X(e^(jω))H(e^(jω))

Convolution in time becomes multiplication in frequency.

**Parseval's Identity:**

Σ |x[n]|² = (1/2π) ∫ over one period |X(e^(jω))|² dω

Total energy is equal in the time and frequency domains.

---

| Low & High Freq. |
|---|
| <img width="1816" height="879" alt="Low HighFreq" src="https://github.com/user-attachments/assets/f3372be3-34a3-4d0b-ad15-70ff63e5dc10" /> |

| Nine Propreties |
|---|
| <img width="1828" height="908" alt="NinePropreties" src="https://github.com/user-attachments/assets/7c852e39-3302-4bb6-a307-c2dde73c0c63" /> |

| Six Pairs |
|---|
| <img width="1786" height="876" alt="SixPairs" src="https://github.com/user-attachments/assets/f7667e43-60e2-427c-902b-39f8acf67dfa" /> |
