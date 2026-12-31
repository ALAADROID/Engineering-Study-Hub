# Question 1 (CTFT)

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


---

# Question 2 – Laplace Transform & LTI Systems

## 1. Zero Initial Conditions

y(0) = 0 and y'(0) = 0

Therefore:

- L{y'(t)} = sY(s)
- L{y''(t)} = s²Y(s)

## 2. Transfer Function

For a differential equation:

y''(t) + 4y'(t) + 3y(t) = x(t)

After Laplace transform:

(s² + 4s + 3)Y(s) = X(s)

H(s) = Y(s)/X(s)

H(s) = 1/(s² + 4s + 3)

## 3. Poles, Zeros and ROC

- Poles: Values that make the denominator zero.
- Zeros: Values that make the numerator zero.
- ROC: Region of Convergence.
- Re(s): Real part of s.

For a causal rational system:

ROC = Re(s) > rightmost pole

## 4. BIBO Stability

BIBO = Bounded Input, Bounded Output.

For a causal rational LTI system:

- All poles in the left half-plane → Stable.
- Any pole in the right half-plane → Unstable.
- Any pole on the imaginary axis → Unstable.

## 5. Unit Step Input

x(t) = u(t)

X(s) = 1/s

Y(s) = X(s) × H(s)

Find the poles of Y(s), then determine its ROC.

For a causal response:

ROC = Re(s) > rightmost pole of Y(s)

## 6. Partial Fraction Expansion

Example:

Y(s) = 1/[s(s+1)(s+3)]

Y(s) = A/s + B/(s+1) + C/(s+3)

Find each coefficient by:

1. Remove its corresponding denominator factor.
2. Substitute the pole value.

## 7. Inverse Laplace Transform

Important pairs:

1/s → u(t)

1/(s+a) → e^(-at)u(t)

Example:

Y(s) = (1/3)/s - (1/2)/(s+1) + (1/6)/(s+3)

y(t) = (1/3)u(t)
       - (1/2)e^(-t)u(t)
       + (1/6)e^(-3t)u(t)


# Question 3 – Z-Transform & DT-LTI Systems

## 1. Important Transform Pairs

x[n] ↔ X(z)
x[n−1] ↔ z⁻¹X(z)
δ[n] ↔ 1
δ[n−2] ↔ z⁻²
aⁿu[n] ↔ 1/(1−az⁻¹)

## 2. Transfer Function

Take the Z-transform using zero initial conditions.

H(z) = Y(z)/X(z)

Example:

y[n] − 0.4y[n−1] = x[n]

Y(z) − 0.4z⁻¹Y(z) = X(z)

H(z) = 1/(1−0.4z⁻¹)
     = z/(z−0.4)

Pole: 0.4
Zero: 0

## 3. ROC

For causal rational systems:

ROC = |z| > magnitude of outermost pole

Example: |z| > 0.4

Draw a circle centered at 0 with radius 0.4.
Shade the outside region.

## 4. BIBO Stability

Stable if ROC includes the unit circle |z| = 1.

For causal systems:
- All poles inside unit circle → Stable.
- Any pole on/outside unit circle → Unstable.

## 5. Impulse Response

h[n] = inverse Z-transform of H(z)

1/(1−az⁻¹) ↔ aⁿu[n]

Example:
h[n] = (0.4)ⁿu[n]

## 6. Finding the Output

Y(z) = X(z) × H(z)

For x[n] = δ[n] − δ[n−2]:

X(z) = 1 − z⁻²

Y(z) = (1−z⁻²)/(1−0.4z⁻¹)

Split into two terms:

Y(z) = 1/(1−0.4z⁻¹)
       − z⁻²/(1−0.4z⁻¹)

Inverse Z-transform:

y[n] = (0.4)ⁿu[n]
       − (0.4)ⁿ⁻²u[n−2]

## 7. Time Shifting

z⁻ᵏX(z) ↔ x[n−k]

Always shift both the exponent and unit step.
