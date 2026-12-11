# Week 9 – Laplace Transform

## 1. Why Laplace Transform?

The Fourier Transform does not exist for every signal.  
For example, a growing exponential signal may cause the Fourier integral to diverge.  
The Laplace Transform extends the Fourier Transform by introducing an exponential convergence factor.

## 2. Bilateral Laplace Transform

**X(s) = ∫₋∞^∞ x(t) · e⁻ˢᵗ dt**

Where:

**s = σ + jω**

- **σ**: Real part.
- **ω**: Imaginary frequency component.

## 3. The s-plane

The s-plane is a two-dimensional complex plane.

- Horizontal axis: Real part (**σ**).
- Vertical axis: Imaginary part (**jω**).

<img width="500" alt="s-plane" src="https://github.com/user-attachments/assets/6df110d3-bb5c-45c0-988b-eb0aa96453b1" />

When **σ = 0**, the Laplace Transform reduces to the Fourier Transform, if the imaginary axis belongs to the ROC.




## 4. Bilateral vs Unilateral

**Bilateral:**

**X(s) = ∫₋∞^∞ x(t) · e⁻ˢᵗ dt**

**Unilateral:**

**X(s) = ∫₀⁻^∞ x(t) · e⁻ˢᵗ dt**

- Bilateral handles signals on both sides of time.
- Unilateral is useful for solving differential equations with initial conditions.



## 5. Region of Convergence (ROC)

ROC is the set of complex values of *s* for which the Laplace integral converges.

**Important Rules:**
1. ROC depends only on the real part of *s*.
2. ROC cannot contain poles.
3. Finite-duration signals have the entire *s*-plane as their ROC.



## 6. Three ROC Shapes

* **Right-sided signal:**
  Re{*s*} > rightmost pole

* **Left-sided signal:**
  Re{*s*} < leftmost pole

* **Two-sided signal:**
  ROC is a vertical strip between poles.



## 7. Important Note

* The same *X*(*s*) can represent different signals if their ROCs are different.
* For a two-sided signal, the ROC is the intersection of the ROCs of its components.
* If the intersection is empty, the Laplace Transform does not exist.



# Part 3 – Standard Laplace Transforms

### Standard Transform Pairs

| Time Domain | Laplace Transform | ROC |
| :--- | :--- | :--- |
| δ(t) | 1 | All s |
| u(t) | 1 / s | Re(s) > 0 |
| e⁻ᵃᵗ u(t) | 1 / (s + a) | Re(s) > -a |
| -e⁻ᵃᵗ u(-t) | 1 / (s + a) | Re(s) < -a |
| tⁿ e⁻ᵃᵗ u(t) | n! / (s + a)ⁿ⁺¹ | Re(s) > -a |

**Important:** Always include the ROC because the same Laplace expression can represent different time signals.
