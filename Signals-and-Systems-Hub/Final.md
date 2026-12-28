# Signals and Systems – Question 1 (CTFT)

## 1. CTFT Definition

X(jω) = ∫₋∞^∞ x(t)e^(−jωt) dt

For x(t) = e^(−at)u(t):

- u(t) = 0 when t < 0
- Therefore, integration starts from 0.

X(jω) = ∫₀^∞ e^(−(a+jω)t) dt

**Main result:**

X(jω) = 1 / (a + jω)

## 2. Magnitude

|X(jω)| = 1 / √(a² + ω²)

To calculate the magnitude at a given ω, substitute its value.

Example: a = 4

- ω = 0 → |X(j0)| = 1/4
- ω = 3 → |X(j3)| = 1/5

## 3. Time Shifting

Property:

x(t − t₀) ↔ e^(−jωt₀)X(jω)

Example:

y(t) = e^(−4(t−2))u(t−2)

Y(jω) = e^(−j2ω) / (4 + jω)

**Remember:** Time shifting changes the phase, not the magnitude.

## 4. Time Differentiation

Property:

dx(t)/dt ↔ jωX(jω)

Example:

X(jω) = 1 / (4 + jω)

Y(jω) = jω / (4 + jω)

## 5. Total Energy

Time-domain formula:

E = ∫₋∞^∞ |x(t)|² dt

For x(t) = e^(−at)u(t):

E = ∫₀^∞ e^(−2at) dt

**Main result:**

E = 1 / (2a)

Example: a = 4

E = 1/8

Parseval's theorem (frequency domain):

E = (1 / 2π) ∫₋∞^∞ |X(jω)|² dω

---

## Quick Exam Checklist

1. **A – CTFT:** Use the definition and integrate.
2. **B – Magnitude:** Use 1 / √(a² + ω²).
3. **C – Shift:** Multiply by e^(−jωt₀).
4. **D – Derivative:** Multiply by jω.
5. **E – Energy:** Use E = 1 / (2a).

## Important Symbols

- ω = Angular frequency (rad/s).
- j = Imaginary unit (j² = −1).
- u(t) = Unit step function.
- t₀ = Time shift.
- E = Total signal energy.
