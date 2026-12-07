# 01. Functions: Theory & Seminar 1 Solutions 📐

Structured lecture notes and step-by-step worked solutions for **Week 1 (Functions)** in **Calculus 1** (*Data Science & Computational Engineering*).

---

## Part I: Lecture Summary — Functions & Their Representations

### 1. Definition & Four Representations
A **function** $f$ is a rule that assigns to each element $x$ in a set $D$ (**domain**) exactly one element $f(x)$ in a set $E$ (**range**).
* **Independent Variable ($x$):** Input value from the domain $D$.
* **Dependent Variable ($y = f(x)$):** Output value in the range $\{f(x) \mid x \in D\}$.
* **Four Ways to Represent a Function:** Verbally (in words), numerically (table of values), visually (graph), and algebraically (explicit formula).

### 2. The Difference Quotient
For $h \neq 0$, the average rate of change of $f$ between $x = a$ and $x = a + h$ is:
$$\frac{f(a + h) - f(a)}{h}$$

### 3. The Vertical Line Test
A curve in the $xy$-plane is the graph of a function of $x$ **if and only if** no vertical line intersects the curve more than once.

### 4. Piecewise Functions & Absolute Value
* **Absolute Value:**
  $$|a| = \begin{cases} a, & \text{if } a \ge 0 \\ -a, & \text{if } a < 0 \end{cases}$$

### 5. Symmetry & Monotonicity
* **Even Function:** $f(-x) = f(x)$ for all $x \in D$ (symmetric about the **$y$-axis**).
* **Odd Function:** $f(-x) = -f(x)$ for all $x \in D$ (symmetric about the **origin**).
* **Increasing on $I$:** $f(x_1) < f(x_2)$ whenever $x_1 < x_2$ in $I$.
* **Decreasing on $I$:** $f(x_1) > f(x_2)$ whenever $x_1 < x_2$ in $I$.

### 6. Lecture Example 6 — Finding Domains (Solved)
* **(a) $y = \sqrt{x + 2}$** *(upper/lower halves $y = \pm\sqrt{x + 2}$)*:
  Requires $x + 2 \ge 0 \implies x \ge -2$.
  $$\text{Domain: } [-2, \infty)$$
* **(b) $g(x) = \frac{1}{x^2 - x}$**:
  Requires $x^2 - x \neq 0 \implies x(x - 1) \neq 0 \implies x \neq 0 \text{ and } x \neq 1$.
  $$\text{Domain: } (-\infty, 0) \cup (0, 1) \cup (1, \infty)$$

---

## Part II: Seminar 1 — Step-by-Step Solutions

### Problem 1: Equality of Functions
**Question:** If $f(x) = x + \sqrt{2 - x}$ and $g(u) = u + \sqrt{2 - u}$, is it true that $f = g$?

**Solution:**
* **Yes, $f = g$.**
* Two functions are equal if they have the **exact same domain** and assign the **same output** to every input in that domain.
* Both functions require $2 - \text{input} \ge 0$, so both share the domain $(-\infty, 2]$, and the letter used for the dummy variable ($x$ vs. $u$) does not change the rule.

---

### Problem 2: Domain Comparison
**Question:** If $f(x) = \frac{x^2 - x}{x - 1}$ and $g(x) = x$, is it true that $f = g$?

**Solution:**
* **No, $f \neq g$.**
* Simplifying $f(x)$ gives:
  $$f(x) = \frac{x(x - 1)}{x - 1} = x, \quad \text{for } x \neq 1$$
* Because division by zero is undefined, $f(1)$ does not exist, so $\text{Domain}(f) = \mathbb{R} \setminus \{1\}$, whereas $\text{Domain}(g) = \mathbb{R}$. Since their domains differ, $f \neq g$.

---

### Problem 3: Vertical Line Test, Domain & Range
**Question:** Determine whether each curve is the graph of a function of $x$. If it is, find its domain and range.

* **Curve (a):**
  * **Not a function of $x$.** A vertical line (such as $x = 0$ or $x = -0.5$) intersects the curve at **three distinct points**, failing the Vertical Line Test.
* **Curve (b):**
  * **Yes, it is a function of $x$** (every vertical line intersects the curve at most once).
  * **Domain:** $[-2, 2]$ (from the closed endpoint at $x = -2$ to the closed endpoint at $x = 2$).
  * **Range:** $[-1, 2]$ (lowest point on the graph is $y = -1$ at $x = 0$, and highest point is $y = 2$ at $x = 2$).

---

### Problem 4: Function Evaluation & Difference Quotient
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

### Problem 5: Finding Domains (and Ranges)

1. **$f(x) = \frac{x + 4}{x^2 - 9}$**
   * Denominator cannot be zero: $x^2 - 9 \neq 0 \implies x \neq \pm 3$.
   * **Domain:** $(-\infty, -3) \cup (-3, 3) \cup (3, \infty)$
   * **Range:** $(-\infty, \infty)$ (as $x \to 3^\pm$, $f(x) \to \pm\infty$, and all real values are attained).

2. **$f(t) = \sqrt[3]{2t - 1}$**
   * Cube roots are defined for all real numbers (positive, negative, and zero).
   * **Domain:** $(-\infty, \infty)$
   * **Range:** $(-\infty, \infty)$

3. **$h(x) = \frac{1}{\sqrt[4]{x^2 - 5x}}$**
   * Even root in the denominator requires strictly positive radicand: $x^2 - 5x > 0 \implies x(x - 5) > 0$.
   * Sign analysis gives $x < 0$ or $x > 5$.
   * **Domain:** $(-\infty, 0) \cup (5, \infty)$
   * **Range:** $(0, \infty)$

4. **$f(u) = \frac{u + 1}{1 + \frac{1}{1 + u}}$**
   * Inner denominator requires $1 + u \neq 0 \implies u \neq -1$.
   * Main denominator requires $1 + \frac{1}{1 + u} \neq 0 \implies \frac{u + 2}{u + 1} \neq 0 \implies u \neq -2$.
   * For $u \neq -1, -2$, simplifying gives:
     $$f(u) = \frac{u + 1}{\frac{u + 2}{u + 1}} = \frac{(u + 1)^2}{u + 2}$$
   * **Domain:** $(-\infty, -2) \cup (-2, -1) \cup (-1, \infty)$
   * **Range:** $(-\infty, -4] \cup [0, \infty)$ *(since $\frac{(u+1)^2}{u+2} = (u + 2) + \frac{1}{u + 2} - 2$, which reaches a local maximum of $-4$ at $u = -3$ and a local minimum of $0$ at $u = -1$ limit)*.

---

### Problem 6: Domains & Graph Descriptions

1. **$f(x) = 2 - 0.4x$**
   * **Domain:** $(-\infty, \infty)$
   * **Graph:** A straight line with slope $m = -0.4$, $y$-intercept $(0, 2)$, and $x$-intercept $(5, 0)$.

2. **$H(t) = \frac{4 - t^2}{2 - t}$**
   * Denominator requires $2 - t \neq 0 \implies t \neq 2$.
   * For $t \neq 2$, $H(t) = \frac{(2 - t)(2 + t)}{2 - t} = 2 + t$.
   * **Domain:** $(-\infty, 2) \cup (2, \infty)$
   * **Graph:** The straight line $y = t + 2$ with an **open circle (removable discontinuity)** at $(2, 4)$.

3. **$g(x) = x - |x|$**
   * **Domain:** $(-\infty, \infty)$
   * Rewriting piecewise:
     $$g(x) = \begin{cases} x - x = 0, & \text{if } x \ge 0 \\ x - (-x) = 2x, & \text{if } x < 0 \end{cases}$$
   * **Graph:** The line $y = 2x$ for $x < 0$, meeting the horizontal ray $y = 0$ along the positive $x$-axis for $x \ge 0$.

4. **$f(x) = \begin{cases} x + 2, & x < 0 \\ 1 - x, & x \ge 0 \end{cases}$**
   * **Domain:** $(-\infty, \infty)$
   * **Graph:** Ray $y = x + 2$ to the left of the $y$-axis ending at an **open circle** $(0, 2)$; ray $y = 1 - x$ starting at a **closed circle** $(0, 1)$ and decreasing to the right.

5. **$f(x) = \begin{cases} x + 9, & x < -3 \\ -2x, & -3 \le x \le 3 \\ -6, & x > 3 \end{cases}$**
   * **Domain:** $(-\infty, \infty)$
   * **Graph:**
     * For $x < -3$: Line $y = x + 9$ approaching a **closed/continuous join** at $(-3, 6)$ (since $-3 + 9 = 6$ and $-2(-3) = 6$).
     * For $-3 \le x \le 3$: Line segment from $(-3, 6)$ through $(0, 0)$ down to $(3, -6)$ (closed endpoint).
     * For $x > 3$: Horizontal ray $y = -6$ continuing smoothly from $(3, -6)$ to the right.

---

### Problem 7: Modeling Real-World Functions

1. **Perimeter of a Rectangle with Fixed Area ($16\text{ m}^2$):**
   * Let $x$ be the length of one side and $y$ be the adjacent side.
   * Area condition: $xy = 16 \implies y = \frac{16}{x}$.
   * Perimeter formula:
     $$P(x) = 2x + 2y = 2x + \frac{32}{x}$$
   * **Domain:** $(0, \infty)$ *(side length must be positive)*.

2. **Surface Area of an Open-Top Square-Base Box ($V = 2\text{ m}^3$):**
   * Let $x$ be the side length of the square base and $h$ be the height of the box.
   * Volume condition: $x^2 h = 2 \implies h = \frac{2}{x^2}$.
   * Surface area (1 square base + 4 rectangular sides):
     $$S(x) = x^2 + 4xh = x^2 + 4x\left(\frac{2}{x^2}\right) = x^2 + \frac{8}{x}$$
   * **Domain:** $(0, \infty)$ *(base side length must be positive)*.
