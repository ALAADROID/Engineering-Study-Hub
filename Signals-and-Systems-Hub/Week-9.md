# Week 9 – Laplace Transform

### 1. Why Laplace Transform?

The Fourier Transform does not exist for every signal.  
For example, a growing exponential signal may cause the Fourier integral to diverge.  
The Laplace Transform extends the Fourier Transform by introducing an exponential convergence factor.

### 2. Bilateral Laplace Transform

**X(s) = ∫₋∞^∞ x(t) · e⁻ˢᵗ dt**

Where:

**s = σ + jω**

- **σ**: Real part.
- **ω**: Imaginary frequency component.

### 3. The s-plane

The s-plane is a two-dimensional complex plane.

- Horizontal axis: Real part (**σ**).
- Vertical axis: Imaginary part (**jω**).

<img width="500" alt="s-plane" src="https://github.com/user-attachments/assets/6df110d3-bb5c-45c0-988b-eb0aa96453b1" />

When **σ = 0**, the Laplace Transform reduces to the Fourier Transform, if the imaginary axis belongs to the ROC.




### 4. Bilateral vs Unilateral

**Bilateral:**

**X(s) = ∫₋∞^∞ x(t) · e⁻ˢᵗ dt**

**Unilateral:**

**X(s) = ∫₀⁻^∞ x(t) · e⁻ˢᵗ dt**

- Bilateral handles signals on both sides of time.
- Unilateral is useful for solving differential equations with initial conditions.



