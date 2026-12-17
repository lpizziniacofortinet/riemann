# Riemann zeta landscape

**See it live: https://lpizziniacofortinet.github.io/riemann/**

An interactive 3D picture of the most famous problem in mathematics, the Riemann hypothesis. It runs in your browser: no install, no sign-up.

![The zeta landscape at height 400: glowing wells line up along the orange critical line](docs/landscape.jpg)

---

## For everyone

### The short version

Prime numbers (2, 3, 5, 7, 11, 13, …) are the numbers that can't be split into smaller whole factors. Every whole number is built out of them, the way molecules are built out of atoms. Yet they seem to turn up at random: sometimes two in a row, sometimes a long gap with none.

In 1859 the mathematician Bernhard Riemann found that the primes aren't random at all. Their spacing is controlled by a special function, called **zeta** and written **ζ**, and in particular by the points where this function equals zero. Mathematicians call those points the **zeros**.

Riemann noticed that every zero he could compute sat on one straight line. He guessed that *all* of them do, infinitely many. That guess is the **Riemann hypothesis**.

For more than 165 years nobody could prove it, and nobody found a zero off the line. Computers checked more than ten trillion zeros, and every one was on the line. But "every one we've checked" isn't a proof. It became one of the seven Millennium Prize Problems, with **one million dollars** offered by the Clay Mathematics Institute for a solution.

### Has it been solved?

Very probably yes, and very recently. On 20 November 2026 the mathematician **Levent Alpöge**, working with Claude (Anthropic's AI), released a proof. It's written in Lean, a programming language for proofs, and computers have checked every step of it. A day later the people who maintain Lean and its library of mathematics certified that the proof is correct. What's still missing is the human side: a written explanation that mathematicians can read and a journal can publish. The first such accounts are appearing, but none has been published yet, and the prize hasn't been awarded. See [For nerds](#status-december-2026) for the details and sources.

### Why should I care?

If it's true, the primes are spread out as evenly as they possibly could be, given that they look random. Hundreds of theorems are written as *"if the Riemann hypothesis is true, then …"*. If the new proof holds up, all of them become facts at once. It's the backbone of how mathematicians understand the primes, and primes are in turn the backbone of the encryption that protects your bank and your messages.

### What am I looking at?

The page has three views. Switch between them with the buttons at the bottom.

#### 1. Landscape

![The first zeros, at heights 14.135, 21.022, 25.011 and 30.425](docs/landscape-first-zeros.jpg)

Imagine ζ as a terrain. Height shows how big the function is, and colour shows the "direction" of its value, which is a complex number. Wherever ζ is zero, the ground plunges into a glowing well, with a beam of light rising from it. The bright orange line running down the middle is Riemann's line. Fly forward and watch: every well lands exactly on the orange line. The little sparks are pulled downhill into the nearest well.

The numbers in the corner are the heart of it. The page counts the zeros in **two independent ways**: once everywhere they could possibly be, and once only on the line. If the hypothesis is true, the two numbers must always match. Watch them match, live, all the way up to height 1000, which covers 649 zeros.

#### 2. Thread

![The value of zeta along the line, drawn as a thread that keeps passing through its axis](docs/thread.jpg)

Walk up the orange line and draw where ζ points at each step. You get a glowing thread spiralling around a central axis. Each time the thread passes *exactly* through the axis, that's a zero. The number next to each crossing is where it happens.

#### 3. Primes

![Adding the zeros' waves one by one: peaks rise at 2, 3, 5, 7, 11 and the other primes](docs/primes-emerging.gif)

This is the magic trick. Each zero produces one wave. Add the waves together, one row at a time as the terrain comes towards you. At first it's noise. Then sharp peaks rise at 2, 3, 5, 7, 11, … and smaller ones at 4, 8, 9, 16, 25, 27, 32, which are powers of primes. The zeros "know" where the primes are.

You can ask it about a number, too. Type any number from 2 to 44 into **Check a number**. The camera glides over, an orange marker stands on that spot, and the page tells you what the waves do there: a tall peak means a prime, a shorter peak means a power of a prime (like 8 = 2³), and no peak means anything else (like 12 = 2² × 3). If you haven't added enough zeros yet, it tells you how many it takes for that number to come into focus.

This isn't a fast way to test for primes: dividing by every number up to √p is far quicker. The point is to watch the zeros *know* the answer.

Then try the slider *"Push the first zero off the line"*. It shows a made-up world where the hypothesis is false: that zero's wave grows louder and louder and drowns the pattern. That's why the line matters.

![Left: all zeros on the line, a clean row of prime peaks. Right: one zero pushed off the line, and a growing swell bends the pattern](docs/primes-counterexample.jpg)

*Left: the real world, 50 zeros, all on the line. Right: the same, with the first zero pushed off the line. The higher the numbers, the more the swell takes over.*

Want to go further? This picture is at the heart of Barry Mazur and William Stein's short, friendly book [*Prime Numbers and the Riemann Hypothesis*](https://wstein.org/rh/) (2016).

### How to use it

| Action | Mouse / touch | Keyboard |
| --- | --- | --- |
| Rotate the view | drag | |
| Zoom | scroll or pinch | |
| Reset the camera | double-click | |
| Play / pause | Play button | Space |
| Jump to the next or previous zero | buttons | ← → |
| Switch view | buttons | 1, 2, 3 |
| Check whether a number is prime (Primes view) | type it in *Check a number* | |
| Move along the line | drag the barcode slider (each tick is a zero) | |

---

## For nerds

Everything below describes exactly what the page computes. Nothing is precomputed or downloaded: there are no tables of zeros and no libraries. It's one self-contained `index.html` of WebGL2 and plain JavaScript.

### Status (December 2026)

On 20 November 2026 Levent Alpöge released a proof of RH, and of the generalized Riemann hypothesis for Dirichlet $`L`$-functions, developed with an internal version of Claude. Alpöge's note describes the argument as a descendant of Stepanov's method, the elementary route to the Riemann hypothesis for curves over finite fields (the Weil conjectures), carried across to the integers. See also the [Wikipedia article](https://en.wikipedia.org/wiki/Alp%C3%B6ge%27s_proof_of_the_Riemann_hypothesis).

The proof is formal. The original Lean development was about 17.4 million lines. A shortened version, [`lsernau/grh-lean`](https://github.com/lsernau/grh-lean), has a readable edition of about 300,000 lines and a compact one of about 76,000. It builds on Mathlib and uses only the standard axioms `propext`, `Classical.choice` and `Quot.sound`. Alpöge's accompanying note is [*Remark*](https://alpo.ge/remark.pdf).

On 21 November 2026 the Lean FRO and the Mathlib Initiative issued a joint statement certifying both the formal statement of RH and the proof: the statement matches Mathlib's vetted `RiemannHypothesis`, the library builds reproducibly, and several independent kernels accept the exported proof. The certification covers RH; the GRH statements sit in a separate file and are not part of its stated scope. A history of those days is in [arXiv:2611.38553](https://arxiv.org/abs/2611.38553).

The human-readable side is now catching up. Expository accounts have appeared on arXiv, for example W. D. Banks, [*The Alpöge–Claude proof of the Riemann hypothesis*](https://arxiv.org/abs/2612.09198), and a step-by-step study of which earlier techniques the proof recombines, [arXiv:2612.00887](https://arxiv.org/abs/2612.00887). As of December 2026 none has been refereed or published in a journal, and the Clay Mathematics Institute still lists the problem as open, with the prize not awarded.

What this page shows doesn't depend on any of that. The zeros, the counts and the explicit formula below are classical, and the live check is a numerical illustration up to height 1000, not a proof.

### The mathematics

This section builds everything from scratch, so each symbol is defined before it is used. If you know complex analysis you can skim the first part.

#### Notation

- **Complex numbers.** A complex number is written $`s = \sigma + it`$, where $`\sigma`$ and $`t`$ are ordinary real numbers and $`i^2 = -1`$. $`\sigma = \mathrm{Re}(s)`$ is the *real part* and $`t = \mathrm{Im}(s)`$ the *imaginary part*. On the page, $`\sigma`$ runs across the terrain and $`t`$ runs along it: $`t`$ is the "height" shown in the corner.
- **Size and direction.** Every complex number $`z`$ can be written $`z = |z|\,e^{i\varphi}`$. $`|z|`$ is its size (modulus) and $`\varphi = \arg z`$ its direction (argument), an angle defined up to multiples of $`2\pi`$. The page draws $`\log|\zeta|`$ as height and $`\arg\zeta`$ as colour.
- **Complex powers.** For a whole number $`n \ge 1`$, $`n^{-s}`$ means $`e^{-s\log n}`$, so
  ```math
  n^{-s} = n^{-\sigma}\, e^{-it\log n} = n^{-\sigma}\bigl(\cos(t\log n) - i\,\sin(t\log n)\bigr).
  ```
  The real part $`\sigma`$ sets its size, $`n^{-\sigma}`$, and $`t`$ only turns it. $`\log`$ is always the natural logarithm.
- **Primes and their logarithms.** $`p`$ always stands for a prime. The *von Mangoldt function* is
  ```math
  \Lambda(n) = \begin{cases} \log p & \text{if } n = p^m \text{ for some prime } p \text{ and some } m \ge 1, \\ 0 & \text{otherwise.} \end{cases}
  ```
  So $`\Lambda(8) = \log 2`$, $`\Lambda(7) = \log 7`$ and $`\Lambda(12) = 0`$.
- **Counting primes.** $`\pi(x)`$ is the number of primes $`\le x`$ (not the number π; the meaning is always clear from the argument). Its weighted cousin, which is easier to work with, is the *Chebyshev function*
  ```math
  \psi(x) = \sum_{n \le x} \Lambda(n).
  ```
  The *logarithmic integral* $`\mathrm{Li}(x) = \int_2^x \frac{dt}{\log t}`$ is the smooth curve that $`\pi(x)`$ follows. The prime number theorem (1896) says $`\pi(x) \approx \mathrm{Li}(x)`$ and, equivalently, $`\psi(x) \approx x`$.
- **Big O.** $`f(x) = O(g(x))`$ means $`|f(x)| \le C\,g(x)`$ for some constant $`C`$ and all large $`x`$: "$`f`$ grows no faster than $`g`$".
- **Gamma.** $`\Gamma`$ is the gamma function, the smooth extension of the factorial: $`\Gamma(n) = (n-1)!`$ for whole numbers, and it is defined for complex arguments too.

#### Zeta and Euler's product

For $`\sigma > 1`$, zeta is defined by the series

```math
\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^{s}} = 1 + \frac{1}{2^s} + \frac{1}{3^s} + \cdots
```

The condition $`\sigma > 1`$ is needed because $`|n^{-s}| = n^{-\sigma}`$, and $`\sum n^{-\sigma}`$ converges only when $`\sigma > 1`$.

**Euler's product** (1737) rewrites the same function as a product over the primes:

```math
\zeta(s) = \prod_{p} \frac{1}{1 - p^{-s}} = \frac{1}{1-2^{-s}} \cdot \frac{1}{1-3^{-s}} \cdot \frac{1}{1-5^{-s}} \cdots
```

*Why it's true:* expand each factor as a geometric series, $`\frac{1}{1-p^{-s}} = 1 + p^{-s} + p^{-2s} + \cdots`$, and multiply them all out. Each term of the result is $`(p_1^{a_1} p_2^{a_2}\cdots)^{-s}`$, and since every whole number factors into primes in exactly one way, each $`n^{-s}`$ appears exactly once. So the product *is* the series. This identity is the whole reason zeta knows about primes: it is unique factorisation written as a formula.

#### Beyond σ > 1: analytic continuation

The series makes no sense for $`\sigma \le 1`$, but the function it defines extends in exactly one smooth (complex-differentiable) way to every $`s \ne 1`$. This extension is called *analytic continuation*, and that extended function is what "ζ" means everywhere else. At $`s = 1`$ it blows up like $`1/(s-1)`$ (a *simple pole*), which matches the fact that $`1 + \tfrac12 + \tfrac13 + \cdots`$ diverges.

The continued zeta has a mirror symmetry, the **functional equation**. With

```math
\xi(s) = \tfrac12\, s(s-1)\, \pi^{-s/2}\, \Gamma\!\left(\tfrac{s}{2}\right) \zeta(s)
```

(here $`\pi`$ is the number 3.14159…), one has $`\xi(s) = \xi(1-s)`$. In words: up to a known, explicit factor, ζ looks the same at $`s`$ and at its reflection $`1-s`$ through the point ½.

How the page actually evaluates ζ where the series diverges is explained under [What the page computes](#what-the-page-computes).

#### Zeros

A *zero* is a point $`s`$ where $`\zeta(s) = 0`$. There are two kinds.

- **Trivial zeros** at $`s = -2, -4, -6, \dots`$. They come from the poles of $`\Gamma(s/2)`$ in the functional equation and carry no mystery.
- **Non-trivial zeros**, written $`\rho = \beta + i\gamma`$ (so $`\beta`$ is the real part of a zero and $`\gamma`$ its height). The Euler product shows there are none with $`\beta > 1`$, since a convergent product of non-zero factors isn't zero. There are none on the line $`\beta = 1`$ either: that is the hard step of the prime number theorem, proved by Hadamard and de la Vallée Poussin in 1896. The functional equation mirrors both facts to $`\beta \le 0`$. So all non-trivial zeros lie in the **critical strip** $`0 < \beta < 1`$.

The zeros come in symmetric groups: if $`\rho`$ is a zero, so are its complex conjugate $`\bar\rho = \beta - i\gamma`$ (because ζ is real on the real axis) and $`1-\rho`$ (by the functional equation). That is why the page only shows $`t > 0`$, and why an off-line zero would always have a partner at the same height on the other side of the line.

#### The hypothesis

**Riemann hypothesis (RH):** every non-trivial zero has $`\beta = \tfrac12`$. In other words, all of them lie on the **critical line** $`\sigma = \tfrac12`$, the orange line on the page.

Why it matters for primes: von Koch (1901) proved RH is equivalent to

```math
\pi(x) = \mathrm{Li}(x) + O\!\left(\sqrt{x}\,\log x\right),
```

that is, the primes never stray from their smooth average by more than about $`\sqrt x`$. More generally, let $`\Theta`$ be the largest real part of any zero (strictly, the supremum $`\sup \beta`$). Then

```math
\psi(x) - x = O\!\left(x^{\Theta} \log^2 x\right),
```

and $`\Theta`$ can't be smaller than ½, because the zeros come in pairs $`\rho, 1-\rho`$. So RH says the error in the prime number theorem is as small as it can possibly be. The Primes view shows the mechanism: each zero contributes a wave of size $`x^{\beta}`$ (see *Primes from zeros* below).

#### Telling whether a zero is on the line: Hardy's Z function

On the critical line $`\zeta(\tfrac12 + it)`$ is a complex number, so "where does it vanish" is hard to see directly. The fix is to rotate it to the real axis. Define the **Riemann–Siegel theta function** and **Hardy's Z function**:

```math
\theta(t) = \arg \Gamma\!\left(\tfrac14 + \tfrac{it}{2}\right) - \frac{t}{2}\log \pi,
\qquad
Z(t) = e^{i\theta(t)}\, \zeta\!\left(\tfrac12 + it\right).
```

Multiplying by $`e^{i\theta(t)}`$ only turns ζ, without changing its size, and the functional equation guarantees that the result is a **real** number for every real $`t`$. So $`|Z(t)| = |\zeta(\tfrac12+it)|`$, and wherever $`Z`$ changes sign, from positive to negative or back, it has passed through 0: there is a zero exactly on the line. Finding zeros on the line becomes finding sign changes of an ordinary real function.

#### Counting all zeros: the argument principle

Sign changes of $`Z`$ only see zeros *on* the line. To check RH you also need to count zeros *anywhere* in the strip, and then compare. The tool is the **argument principle** from complex analysis: walk around a closed loop and count how many full turns $`f`$ makes; that number is the number of zeros of $`f`$ inside the loop (minus the poles).

Applied to the rectangle $`0 < \sigma < 1`$, $`0 < t \le T`$, and simplified with the functional equation, it gives the number of non-trivial zeros with $`0 < \gamma \le T`$:

```math
N(T) = \frac{\theta(T)}{\pi} + 1 + S(T), \qquad S(T) = \frac{1}{\pi} \arg \zeta\!\left(\tfrac12 + iT\right).
```

Here $`\arg\zeta`$ isn't taken modulo $`2\pi`$. It is followed continuously, counting full turns, along the path $`2 \to 2 + iT \to \tfrac12 + iT`$, starting from $`\arg\zeta(2) = 0`$. $`S(T)`$ is small and wiggly. Dropping it, and using the first terms of θ below, gives the smooth **Riemann–von Mangoldt formula**:

```math
N(T) \approx \frac{T}{2\pi} \log \frac{T}{2\pi e} + \frac78.
```

So the zeros get denser as you go up: about $`\tfrac{1}{2\pi}\log\tfrac{T}{2\pi}`$ of them per unit of height.

### What the page computes

**How ζ is evaluated: Euler–Maclaurin summation.** This is a different Euler idea from the product above, and it's what makes ζ computable inside the strip, where the series $`\sum n^{-s}`$ diverges.

The idea: add the first $`N-1`$ terms of the series by hand, and replace the whole infinite tail $`\sum_{n \ge N} n^{-s}`$ by the integral $`\int_N^\infty x^{-s}\,dx = \frac{N^{1-s}}{s-1}`$, plus a few corrections for the difference between a sum and an integral. The *Euler–Maclaurin formula* says exactly what those corrections are: half of the first tail term, $`N^{-s}/2`$, then terms built from derivatives of $`x^{-s}`$ at $`N`$, weighted by the **Bernoulli numbers** $`B_2 = \tfrac16,\ B_4 = -\tfrac1{30},\ B_6 = \tfrac1{42},\ B_8 = -\tfrac1{30},\ B_{10} = \tfrac5{66},\ \dots`$ Every term here makes sense for any $`s \ne 1`$, so the formula computes the analytic continuation of ζ directly. Nothing divergent is being summed.

With $`K`$ correction terms:

```math
\zeta(s) \approx \underbrace{\sum_{n=1}^{N-1} n^{-s}}_{\text{done by hand}} + \underbrace{\frac{N^{-s}}{2} + \frac{N^{1-s}}{s-1}}_{\text{tail as an integral}}
+ \underbrace{\sum_{k=1}^{K} \frac{B_{2k}}{(2k)!}\, s(s+1)\cdots(s+2k-2)\, N^{-s-2k+1}}_{\text{Bernoulli corrections}}.
```

The product $`s(s+1)\cdots(s+2k-2)`$ (a *rising factorial*, with $`2k-1`$ factors) comes from differentiating $`x^{-s}`$ repeatedly. The error is about the size of the first omitted correction. It is tiny as long as $`N`$ is somewhat larger than $`|s|/2\pi`$, so $`N`$ has to grow with the height $`t`$. $`\lceil y \rceil`$ below means $`y`$ rounded up to a whole number.

**ζ in the strip (GPU).** The formula above with $`K = 5`$ Bernoulli corrections and $`N = \lceil 0.25\,|t| \rceil + 12`$, so the first $`N-1`$ terms are added by hand.

The same pass also returns the derivative $`\zeta'(s)`$ exactly, by differentiating every term including the rising-factorial products. Both are written to a 256 × 1024 half-float texture covering $`\sigma \in [-1.5,\, 2.5]`$ and a 51.2-unit window of $`t`$ with step $`\Delta t = 0.05`$. That texture is a ring buffer: as you move, only the new rows are computed.

**Precision.** At $`t \approx 1000`$ the phase $`t \log n`$ is in the thousands of radians, too large for float32. So the CPU reduces the phase at each 128-row block's centre $`t_0`$ in double precision, and the GPU adds only the small offset:

```math
n^{-s} = n^{-\sigma}\, e^{-i\,[\,(t_0 \log n) \bmod 2\pi\,]}\; e^{-i\,(t - t_0)\log n}.
```

This keeps the field accurate at any height.

**The surface.** The height is

```math
h = 1.15\; f\!\left(\tfrac12 \log\!\left(|\zeta|^2 + \varepsilon^2\right)\right),
\qquad
f(L) = \begin{cases} L & L \le 0 \\ 2.4\,\bigl(1 - e^{-L/2.4}\bigr) & L > 0 \end{cases},
\qquad \varepsilon = 0.035.
```

In other words, it's $`\log|\zeta|`$ with the wells clipped at depth $`\log\varepsilon`$ and the hills softly capped. Normals come from the *exact* gradient, by the Cauchy–Riemann equations, so the lighting needs no finite differences:

```math
\nabla \log|\zeta| = \left( \mathrm{Re}\frac{\zeta'}{\zeta},\; -\mathrm{Im}\frac{\zeta'}{\zeta} \right).
```

Hue is $`\arg\zeta`$ mapped onto a cyclic palette. The thin lines are level curves of $`\log|\zeta|`$ (every 0.45) and of $`\arg\zeta`$ (every π/6). The critical strip, its edges at σ = 0 and 1, and the critical line are drawn analytically in the fragment shader, with glow proportional to $`1/(|\zeta|^2 + c)`$ at the zeros.

**Sparks.** About 6000 particles, advanced on the GPU with transform feedback, follow the Newton flow

```math
\dot s = -\frac{\zeta(s)}{\zeta'(s)}
\quad\Longrightarrow\quad
\frac{d}{d\tau}\,\zeta(s(\tau)) = -\zeta(s(\tau)),
```

with the speed normalised. Along this flow $`\arg\zeta`$ stays constant and $`|\zeta|`$ decays exponentially, so every trajectory ends at a zero, or leaves the window.

**Zeros (CPU, double precision).** Euler–Maclaurin with $`K = 6`$ and $`N = \lceil 0.4\,|t| \rceil + 16`$. θ comes from its Stirling series, an expansion for large $`t`$ that avoids evaluating Γ:

```math
\theta(t) \approx \frac{t}{2}\log\frac{t}{2\pi e} - \frac{\pi}{8} + \frac{1}{48t} + \frac{7}{5760t^3} + \frac{31}{80640t^5}.
```

$`Z(t)`$ is sampled every 0.02 for $`9 < t \le 1000`$, in small slices between frames so the page never stalls. Each sign change is refined by 36 bisection steps, with $`N = \lceil 0.6\,|t| \rceil + 16`$. The same samples of $`\zeta(\tfrac12 + it)`$ feed the Thread view.

Checked against published values:

| | found by the page | published | error |
| --- | --- | --- | --- |
| zeros below t = 1000 | 649 | 649 | 0 |
| first zero γ₁ | 14.134725141735 | 14.134725141735 | 2 × 10⁻¹⁴ |
| γ₂ | 21.022039638772 | 21.022039638772 | 3 × 10⁻¹⁴ |
| γ₁₀ | 49.773832477670 | 49.773832477672 | 2 × 10⁻¹² |
| γ₁₀₀ | 236.524229665763 | 236.524229665816 | 5 × 10⁻¹¹ |

Low down, the error is set by the bisection; higher up, by the truncation of Euler–Maclaurin in double precision.

Sign changes alone could miss two zeros that fall inside one 0.02 step. What rules that out is the count: the 649 sign changes agree with $`N(1000) = 649`$ from the argument principle (see the live check below), so every zero in the range is accounted for. Consistently, the smallest gap between the zeros found is 0.31, far above the sampling step.

**The live RH check.** The corner of the Landscape view shows two counts:

1. $`N(T)`$ from the argument principle: $`\arg\zeta`$ is tracked continuously along σ from 2.5 down to ½ at height $`T`$ in 64 steps, then combined with $`\theta(T)`$. This counts every zero in the strip, *on or off the line*.
2. The number of sign changes of $`Z`$ below $`T`$, which counts only zeros *on* the line.

RH up to height $`T`$ is exactly the statement that these two counts agree. They agree all the way to $`T = 1000`$. (For example, at $`T = 400`$ both give 202.)

This is the classic Riemann–Turing style of verification, in miniature. It's not a rigorous proof up to 1000, because it uses floating point and doesn't bound the arg step. But it is the right idea.

**Primes from zeros.** Start from von Mangoldt's *explicit formula* (1895), an exact identity linking the prime-counting function ψ to the zeros. Here $`\psi_0`$ is ψ with its value at each jump taken halfway, and the sum runs over all non-trivial zeros ρ, paired with their conjugates:

```math
\psi_0(x) = x - \sum_{\rho} \frac{x^{\rho}}{\rho} - \log 2\pi - \tfrac12 \log\!\left(1 - x^{-2}\right).
```

ψ is a staircase that jumps by $`\Lambda(n)`$ at each $`n`$, so its derivative is a row of spikes: *Dirac deltas* $`\delta`$, infinitely thin peaks of total area 1. Differentiate the formula, set $`x = e^{u}`$ (so a jump at $`n`$ sits at $`u = \log n`$) and multiply by $`e^{-u/2}`$. Assuming RH, so that $`\rho = \tfrac12 \pm i\gamma`$, this gives

```math
\sum_{n} \frac{\Lambda(n)}{\sqrt n}\, \delta(u - \log n) \;=\; e^{u/2} \;-\; \sum_{\gamma > 0} 2\cos(\gamma u) \;-\; (\text{tiny terms from the trivial zeros}).
```

Row $`K`$ of the Primes terrain is therefore the truncated, tapered sum

```math
F_K(u) = -\sum_{k=1}^{K} 2\left(1 - \frac{\gamma_k^2}{\gamma_{K+1}^2}\right) \cos(\gamma_k u),
\qquad x = e^{u} \in [1.6,\ 45].
```

It's computed on the GPU from the zeros found above. The Riesz-type taper $`1 - \gamma^2/T^2`$ tames the Gibbs ringing of a hard cut-off. As $`K`$ grows, $`F_K`$ converges, in the sense of distributions, to spikes at prime powers $`p^m`$ of height $`\log p / p^{m/2}`$, sitting on a smooth $`-e^{u/2}`$ background. That's why 2, 3, 5, 7 stand tall and 4, 8, 9, … are shorter.

**Check a number.** For $`2 \le n \le 44`$ the page factors $`n`$ by trial division, which is the ground truth, and reports what the terrain should show there: a peak of height $`\Lambda(n)/\sqrt n`$, that is $`\log p/\sqrt n`$ when $`n = p^m`$, or no peak when $`\Lambda(n) = 0`$. A peak's width in $`u`$ is about $`\pi/\gamma_K`$, while $`n`$ and $`n \pm 1`$ are about $`1/n`$ apart. So $`n`$ comes into focus only once $`\gamma_K \gtrsim \pi n`$, and the page reports the first $`K`$ for which that holds. Since $`N(T) \sim \tfrac{T}{2\pi}\log T`$, that means on the order of $`\tfrac{n}{2}\log n`$ zeros for a number $`n`$. This is far more work than trial division, which needs about $`\sqrt n`$ steps: the explicit formula is a window into the primes, not a primality test.

**The counterexample slider.** It moves the first zero to $`\beta \ne \tfrac12`$, which multiplies its wave by

```math
x^{\beta - 1/2} = e^{(\beta - 1/2)\,u}.
```

For any $`\beta > \tfrac12`$ that wave eventually outgrows every other term. This is the mechanism behind $`\psi(x) - x = O(x^{\Theta}\log^2 x)`$.

The slider is a hypothetical, and a simplified one. A real off-line zero would come paired with its mirror at $`1-\beta`$, whose wave decays instead. The page leaves that partner out.

### Rendering

- WebGL2 with float render targets (`EXT_color_buffer_float`).
- 4× MSAA HDR scene, then a 6-level dual-filter bloom and ACES-style tone mapping, with a little film grain.
- Meshes are generated from `gl_VertexID` and `gl_InstanceID`, so there are no vertex buffers. The landscape is about 220 × 1020 quads.
- Labels are HTML, projected each frame and skipped where they would overlap.
- Resolution drops automatically if frames run slow.
- It needs a WebGL2 browser with hardware acceleration: any current Chrome, Edge, Firefox or Safari.

### Limits

- Zeros are found only up to $`t = 1000`$. Beyond that, Euler–Maclaurin gets expensive, and a Riemann–Siegel or Odlyzko–Schönhage implementation would be the way to go.
- The surface stores ζ in half floats (about 3 significant digits). That is plenty for the picture, but the zero heights shown are the double-precision ones from the CPU.
- The Primes view uses the first 160 zeros, up to $`\gamma \approx 334`$.

### Run it locally

```sh
git clone https://github.com/lpizziniacofortinet/riemann.git
cd riemann
python3 -m http.server   # then open http://localhost:8000
```

Opening `index.html` directly from disk works too.

### Further reading

- B. Riemann, *Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse* (1859): the 8-page paper where it all started.
- H. M. Edwards, *Riemann's Zeta Function* (1974).
- E. C. Titchmarsh, *The Theory of the Riemann Zeta-Function*, 2nd ed. (1986).
- L. Alpöge, [*Remark*](https://alpo.ge/remark.pdf) (2026), and the formal proof [`lsernau/grh-lean`](https://github.com/lsernau/grh-lean).
- B. Mazur & W. Stein, *Prime Numbers and the Riemann Hypothesis* (2016): the Primes view is the picture at the heart of this book.

## License

MIT. See [LICENSE](LICENSE).
