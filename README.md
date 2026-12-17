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

**Zeta.** For $`\mathrm{Re}(s) > 1`$:

```math
\zeta(s) \;=\; \sum_{n=1}^{\infty} \frac{1}{n^{s}} \;=\; \prod_{p\ \text{prime}} \frac{1}{1 - p^{-s}}
```

The product on the right, Euler's product, is what ties ζ to the primes. ζ continues analytically to the whole complex plane except for a simple pole at $`s = 1`$, and it satisfies the functional equation

```math
\xi(s) = \xi(1-s), \qquad \xi(s) = \tfrac12\, s(s-1)\, \pi^{-s/2}\, \Gamma\!\left(\tfrac{s}{2}\right) \zeta(s).
```

**Zeros.** The trivial zeros are $`s = -2, -4, -6, \dots`$. All the others, the non-trivial zeros $`\rho = \beta + i\gamma`$, lie in the critical strip $`0 < \beta < 1`$. They are symmetric under $`\rho \mapsto \bar\rho`$ and $`\rho \mapsto 1-\rho`$.

**The hypothesis.** Every non-trivial zero has $`\beta = \tfrac12`$, i.e. lies on the critical line. Equivalently (von Koch, 1901):

```math
\pi(x) = \mathrm{Li}(x) + O\!\left(\sqrt{x}\,\log x\right).
```

More generally, if $`\Theta = \sup \beta`$ over all zeros, then

```math
\psi(x) - x = O\!\left(x^{\Theta} \log^2 x\right),
```

and $`\Theta`$ can't be smaller than ½. So RH is precisely the statement that the error in the prime number theorem is as small as it can possibly be.

**Hardy's Z function.** With the Riemann–Siegel theta function

```math
\theta(t) = \arg \Gamma\!\left(\tfrac14 + \tfrac{it}{2}\right) - \frac{t}{2}\log \pi,
\qquad
Z(t) = e^{i\theta(t)}\, \zeta\!\left(\tfrac12 + it\right),
```

$`Z(t)`$ is real for real $`t`$. So zeros on the line show up as sign changes of $`Z`$.

**Counting zeros.** By the argument principle, the number of zeros with $`0 < \gamma \le T`$ *anywhere in the strip* is

```math
N(T) = \frac{\theta(T)}{\pi} + 1 + S(T), \qquad S(T) = \frac{1}{\pi} \arg \zeta\!\left(\tfrac12 + iT\right).
```

Here the argument is taken by continuous variation along the segments $`2 \to 2 + iT \to \tfrac12 + iT`$. The smooth part is the Riemann–von Mangoldt formula:

```math
N(T) \approx \frac{T}{2\pi} \log \frac{T}{2\pi e} + \frac78.
```

### What the page computes

**ζ in the strip (GPU).** Euler–Maclaurin summation with 5 Bernoulli corrections:

```math
\zeta(s) \approx \sum_{n=1}^{N-1} n^{-s} + \frac{N^{-s}}{2} + \frac{N^{1-s}}{s-1}
+ \sum_{k=1}^{5} \frac{B_{2k}}{(2k)!}\, s(s+1)\cdots(s+2k-2)\, N^{-s-2k+1},
\qquad N = \lceil 0.25\,|t| \rceil + 12.
```

The same pass also returns $`\zeta'(s)`$ analytically, by differentiating every term including the rising-factorial products. Both are written to a 256 × 1024 half-float texture covering $`\sigma \in [-1.5,\, 2.5]`$ and a 51.2-unit window of $`t`$ with step $`\Delta t = 0.05`$. That texture is a ring buffer: as you move, only the new rows are computed.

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

**Zeros (CPU, double precision).** Euler–Maclaurin with $`N = \lceil 0.4\,|t| \rceil + 16`$ and 6 Bernoulli terms. θ comes from its Stirling series:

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

**Primes from zeros.** Start from von Mangoldt's explicit formula:

```math
\psi_0(x) = x - \sum_{\rho} \frac{x^{\rho}}{\rho} - \log 2\pi - \tfrac12 \log\!\left(1 - x^{-2}\right).
```

Differentiate it, set $`x = e^{u}`$ and multiply by $`e^{-u/2}`$. Assuming RH, so that $`\rho = \tfrac12 \pm i\gamma`$, this gives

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
