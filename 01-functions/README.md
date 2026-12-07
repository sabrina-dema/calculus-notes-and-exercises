# 01. Functions: Theory & Seminar 1 Solutions

Structured lecture notes and step-by-step worked solutions for **Week 1 (Functions)** in **Calculus 1** (*Data Science & Computational Engineering*).

---

## Part I: Lecture Summary — Functions & Their Representations

### 1. Definition & Four Representations
A **function** $f$ is a rule that assigns to each element $x$ in a set $D$ (**domain**) exactly one element $f(x)$ in a set $E$ (**range**).

* **Independent Variable ($x$):** Input value from the domain $D$.
* **Dependent Variable ($y = f(x)$):** Output value in the range.
* **Four Representations:** Verbally (in words), numerically (table of values), visually (graph), and algebraically (explicit formula).

### 2. The Difference Quotient
For $h \neq 0$, the average rate of change of $f$ between $x = a$ and $x = a + h$ is:

$$\frac{f(a + h) - f(a)}{h}$$

### 3. The Vertical Line Test
A curve in the $xy$-plane is the graph of a function of $x$ **if and only if** no vertical line intersects the curve more than once.

### 4. Absolute Value Function
For any real number $a$, the absolute value is defined as:

$$|a| = \begin{cases} a, & a \ge 0 \\ -a, & a < 0 \end{cases}$$

### 5. Symmetry & Monotonicity
* **Even Function:** $f(-x) = f(x)$ for all $x \in D$ (symmetric about the $y$-axis).
* **Odd Function:** $f(-x) = -f(x)$ for all $x \in D$ (symmetric about the origin).
* **Increasing on $I$:** $f(x_1) < f(x_2)$ whenever $x_1 < x_2$ in $I$.
* **Decreasing on $I$:** $f(x_1) > f(x_2)$ whenever $x_1 < x_2$ in $I$.

### 6. Lecture Example 6 — Finding Domains (Solved)

* **(a)** For $y = \sqrt{x + 2}$, we require $x + 2 \ge 0 \implies x \ge -2$:

$$\text{Domain} = [-2, \infty)$$

* **(b)** For $g(x) = \frac{1}{x^2 - x}$, we require $x^2 - x \neq 0 \implies x(x - 1) \neq 0$, so $x \neq 0$ and $x \neq 1$:

$$\text{Domain} = (-\infty, 0) \cup (0, 1) \cup (1, \infty)$$

---

## Part II: Seminar 1 — Step-by-Step Solutions

### Problem 1: Equality of Functions
**Question:** Determine whether $f = g$ for:

$$f(x) = x + \sqrt{2 - x} \qquad \text{and} \qquad g(u) = u + \sqrt{2 - u}$$

**Solution:**
**Yes, $f = g$.** Two functions are equal if they have the exact same domain and assign the same output to every input. Both functions require $2 - \text{input} \ge 0$, so both share the domain $(-\infty, 2]$, and changing the variable letter from $x$ to $u$ does not change the rule.

---

### Problem 2: Domain Comparison
**Question:** Determine whether $f = g$ for:

$$f(x) = \frac{x^2 - x}{x - 1} \qquad \text{and} \qquad g(x) = x$$

**Solution:**
**No, $f \neq g$.** Factoring the numerator gives:

$$f(x) = \frac{x(x - 1)}{x - 1} = x, \quad x \neq 1$$

Because division by zero is undefined, $f(1)$ does not exist. Therefore, the domain of $f$ is $(-\infty, 1) \cup (1, \infty)$, whereas the domain of $g$ is $(-\infty, \infty)$. Since their domains differ, $f \neq g$.

---

### Problem 3: Vertical Line Test, Domain & Range
**Question:** Determine whether each curve is the graph of a function of $x$. If it is, find its domain and range.

* **Curve (a):** **Not a function of $x$.** A vertical line (such as $x = 0$) intersects the curve at three distinct points, failing the Vertical Line Test.
* **Curve (b):** **Yes, it is a function of $x$** (no vertical line intersects the curve more than once).
  * **Domain:** $[-2, 2]$
  * **Range:** $[-1, 2]$

---

### Problem 4: Function Evaluation
**Question:** If $f(x) = 3x^2 - x + 2$, evaluate $f(2)$, $f(-2)$, $f(a)$, $f(-a)$, $f(a + 1)$, $2f(a)$, $f(2a)$, $f(a^2)$, $[f(a)]^2$, and $f(a + h)$.

**Solution:**

1. $f(2) = 3(2)^2 - 2 + 2 = 12$
2. $f(-2) = 3(-2)^2 - (-2) + 2 = 12 + 2 + 2 = 16$
3. $f(a) = 3a^2 - a + 2$
4. $f(-a) = 3(-a)^2 - (-a) + 2 = 3a^2 + a + 2$
5. $f(a + 1) = 3(a + 1)^2 - (a + 1) + 2 = 3(a^2 + 2a + 1) - a - 1 + 2 = 3a^2 + 5a + 4$
6. $2f(a) = 2(3a^2 - a + 2) = 6a^2 - 2a + 4$
7. $f(2a) = 3(2a)^2 - (2a) + 2 = 12a^2 - 2a + 2$
8. $f(a^2) = 3(a^2)^2 - a^2 + 2 = 3a^4 - a^2 + 2$
9. $[f(a)]^2 = (3a^2 - a + 2)^2 = 9a^4 - 6a^3 + 13a^2 - 4a + 4$
10. $f(a + h) = 3(a + h)^2 - (a + h) + 2 = 3a^2 + 6ah + 3h^2 - a - h + 2$

---

### Problem 5: Finding Domains and Ranges

#### 1. Rational Function

$$f(x) = \frac{x + 4}{x^2 - 9}$$

The denominator cannot be zero: $x^2 - 9 \neq 0 \implies x \neq \pm 3$.

$$\text{Domain} = (-\infty, -3) \cup (-3, 3) \cup (3, \infty), \qquad \text{Range} = (-\infty, \infty)$$

#### 2. Cube Root Function

$$f(t) = \sqrt[3]{2t - 1}$$

Cube roots are defined for all real numbers.

$$\text{Domain} = (-\infty, \infty), \qquad \text{Range} = (-\infty, \infty)$$

#### 3. Fourth Root in Denominator

$$h(x) = \frac{1}{\sqrt[4]{x^2 - 5x}}$$

An even root in the denominator requires $x^2 - 5x > 0 \implies x(x - 5) > 0$, so $x < 0$ or $x > 5$.

$$\text{Domain} = (-\infty, 0) \cup (5, \infty), \qquad \text{Range} = (0, \infty)$$

#### 4. Compound Rational Function

$$f(u) = \frac{u + 1}{1 + \frac{1}{1 + u}}$$

The inner denominator requires $1 + u \neq 0 \implies u \neq -1$, and the main denominator requires $\frac{u + 2}{u + 1} \neq 0 \implies u \neq -2$. Simplifying gives $f(u) = \frac{(u + 1)^2}{u + 2}$ for $u \neq -1, -2$.

$$\text{Domain} = (-\infty, -2) \cup (-2, -1) \cup (-1, \infty), \qquad \text{Range} = (-\infty, -4] \cup [0, \infty)$$

---

### Problem 6: Domains & Graph Descriptions

#### 1. Linear Function

$$f(x) = 2 - 0.4x$$

* **Domain:** $(-\infty, \infty)$
* **Graph:** Straight line with slope $m = -0.4$, $y$-intercept $(0, 2)$, and $x$-intercept $(5, 0)$.

#### 2. Rational Function with Removable Discontinuity

$$H(t) = \frac{4 - t^2}{2 - t}$$

* **Domain:** $(-\infty, 2) \cup (2, \infty)$
* **Graph:** Simplifies to $H(t) = 2 + t$ for $t \neq 2$; straight line $y = t + 2$ with an open circle at $(2, 4)$.

#### 3. Absolute Value Difference

$$g(x) = x - |x|$$

* **Domain:** $(-\infty, \infty)$
* **Graph:** Equals $2x$ for $x < 0$ and $0$ for $x \ge 0$ (line $y = 2x$ on the left meeting the positive $x$-axis at the origin).

#### 4. Two-Piece Function

$$f(x) = \begin{cases} x + 2, & x < 0 \\ 1 - x, & x \ge 0 \end{cases}$$

* **Domain:** $(-\infty, \infty)$
* **Graph:** Ray $y = x + 2$ for $x < 0$ ending at an open circle $(0, 2)$; ray $y = 1 - x$ for $x \ge 0$ starting at a closed circle $(0, 1)$.

#### 5. Three-Piece Function

$$f(x) = \begin{cases} x + 9, & x < -3 \\ -2x, & -3 \le x \le 3 \\ -6, & x > 3 \end{cases}$$

* **Domain:** $(-\infty, \infty)$
* **Graph:** Continuous piecewise line joining $(-3, 6)$ to $(3, -6)$ and continuing horizontally as $y = -6$ for $x > 3$.

---

### Problem 7: Modeling Real-World Functions

#### 1. Perimeter of a Rectangle with Fixed Area ($16\text{ m}^2$)
Let $x$ be the length of one side and $y$ be the adjacent side. From $xy = 16$, we get $y = \frac{16}{x}$:

$$P(x) = 2x + \frac{32}{x}, \qquad \text{Domain} = (0, \infty)$$

#### 2. Surface Area of an Open-Top Square-Base Box ($V = 2\text{ m}^3$)
Let $x$ be the base side length and $h$ be the height. From $x^2 h = 2$, we get $h = \frac{2}{x^2}$:

$$S(x) = x^2 + 4xh = x^2 + \frac{8}{x}, \qquad \text{Domain} = (0, \infty)$$
