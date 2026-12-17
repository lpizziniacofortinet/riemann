# Riemann zeta landscape

**See it live: https://lpizziniacofortinet.github.io/riemann/**

An interactive 3D picture of the most famous unsolved problem in mathematics, the Riemann hypothesis. It runs in your browser: no install, no sign-up.

---

## For everyone

### The short version

Prime numbers (2, 3, 5, 7, 11, 13, …) are the numbers that can't be split into smaller whole factors. Every whole number is built out of them, the way molecules are built out of atoms. Yet they seem to turn up at random: sometimes two in a row, sometimes a long gap with none.

In 1859 the mathematician Bernhard Riemann found that the primes aren't random at all. Their spacing is controlled by a special function, called **zeta** and written **ζ**, and in particular by the points where this function equals zero. Mathematicians call those points the **zeros**.

Riemann noticed that every zero he could compute sat on one straight line. He guessed that *all* of them do, infinitely many. That guess is the **Riemann hypothesis**.

More than 165 years later, nobody has proved it or found a zero off the line. Computers have checked more than ten trillion zeros, and every one is on the line. But "every one we've checked" isn't a proof. The Clay Mathematics Institute offers **one million dollars** to whoever settles it.

### Why should I care?

If it's true, the primes are spread out as evenly as they possibly could be, given that they look random. Hundreds of theorems are written as *"if the Riemann hypothesis is true, then …"*. A proof would turn all of them into facts at once. It's the backbone of how mathematicians understand the primes, and primes are in turn the backbone of the encryption that protects your bank and your messages.

### What am I looking at?

The page has three views. Switch between them with the buttons at the bottom.

**1. Landscape.** Imagine ζ as a terrain. Height shows how big the function is, and colour shows the "direction" of its value, which is a complex number. Wherever ζ is zero, the ground plunges into a glowing well, with a beam of light rising from it. The bright orange line running down the middle is Riemann's line. Fly forward and watch: every well lands exactly on the orange line. The little sparks are pulled downhill into the nearest well.

The numbers in the corner are the heart of it. The page counts the zeros in **two independent ways**: once everywhere they could possibly be, and once only on the line. If the hypothesis is true, the two numbers must always match. Watch them match, live, all the way up to height 1000, which covers 649 zeros.

**2. Thread.** Walk up the orange line and draw where ζ points at each step. You get a glowing thread spiralling around a central axis. Each time the thread passes *exactly* through the axis, that's a zero.

**3. Primes.** This is the magic trick. Each zero produces one wave. Add the waves together, one row at a time as the terrain comes towards you. At first it's noise. Then sharp peaks rise at 2, 3, 5, 7, 11, … and smaller ones at 4, 8, 9, 16, 25, 27, 32, which are powers of primes. The zeros "know" where the primes are.

Then try the slider *"Push the first zero off the line"*. It shows a made-up world where the hypothesis is false: that zero's wave grows louder and louder and drowns the pattern. That's why the line matters.

### How to use it

| Action | Mouse / touch | Keyboard |
| --- | --- | --- |
| Rotate the view | drag | |
| Zoom | scroll or pinch | |
| Reset the camera | double-click | |
| Play / pause | Play button | Space |
| Jump to the next or previous zero | buttons | ← → |
| Switch view | buttons | 1, 2, 3 |
| Move along the line | drag the barcode slider (each tick is a zero) | |

---

## For nerds

Everything below describes exactly what the page computes. Nothing is precomputed or downloaded: there are no tables of zeros and no libraries. It's one self-contained `index.html` of WebGL2 and plain JavaScript.

### The mathematics

**Zeta.** For Re(s) > 1, ζ(s) = Σ_{n≥1} n^(−s) = Π_p (1 − p^(−s))^(−1), the Euler product, which ties ζ to the primes. ζ continues analytically to ℂ \ {1}, with a simple pole of residue 1 at s = 1, and satisfies the functional equation

  ξ(s) = ξ(1 − s), where ξ(s) = ½ s(s − 1) π^(−s/2) Γ(s/2) ζ(s).

**Zeros.** The trivial zeros are s = −2, −4, −6, …. All the others, the non-trivial zeros ρ = β + iγ, lie in the critical strip 0 < β < 1. They are symmetric under ρ ↦ ρ̄ and ρ ↦ 1 − ρ.

**The hypothesis.** Every non-trivial zero has β = ½, i.e. lies on the critical line. Equivalently (von Koch, 1901): π(x) = Li(x) + O(√x log x). More generally, if Θ = sup β, then ψ(x) − x = O(x^Θ log² x), and Θ can't be smaller than ½. So RH is precisely the statement that the error in the prime number theorem is as small as it can possibly be.

**Hardy's Z function.** With the Riemann–Siegel theta function θ(t) = arg Γ(¼ + it/2) − (t/2) log π, the function Z(t) = e^(iθ(t)) ζ(½ + it) is real for real t. So zeros on the line show up as sign changes of Z.

**Counting zeros.** By the argument principle, the number of zeros with 0 < γ ≤ T *anywhere in the strip* is

  N(T) = θ(T)/π + 1 + S(T), where S(T) = (1/π) arg ζ(½ + iT).

Here the argument is taken by continuous variation along the segments 2 → 2 + iT → ½ + iT. The smooth part is the Riemann–von Mangoldt formula N(T) ≈ (T/2π) log(T/2πe) + 7/8.

### What the page computes

**ζ in the strip (GPU).** Euler–Maclaurin summation with N terms and 5 Bernoulli corrections:

  ζ(s) ≈ Σ_{n<N} n^(−s) + ½ N^(−s) + N^(1−s)/(s − 1) + Σ_{k=1}^{5} B_{2k}/(2k)! · s(s+1)…(s+2k−2) · N^(−s−2k+1),

with N = ⌈0.25|t|⌉ + 12. The same pass also returns ζ′(s) analytically, by differentiating every term including the rising-factorial products. Both are written to a 256 × 1024 RGBA16F texture covering σ ∈ [−1.5, 2.5] and a 51.2-unit window of t at Δt = 0.05. That texture is a ring buffer: as you move, only the new rows are computed.

**Precision.** At t ≈ 1000 the phase t·log n is in the thousands of radians, too large for float32. So the CPU reduces the phase at each 128-row block's centre t₀ in double precision, (t₀ log n) mod 2π, and the GPU adds only the small offset (t − t₀) log n. This keeps the field accurate at any height.

**The surface.** The height is h = 1.15·f(½ log(|ζ|² + ε²)) with ε = 0.035, where f(L) = L for L ≤ 0 and f(L) = 2.4(1 − e^(−L/2.4)) for L > 0. In other words, it's log|ζ| with the wells clipped at depth log ε and the hills softly capped. Normals come from the *exact* gradient: ∇ log|ζ| = (Re ζ′/ζ, −Im ζ′/ζ), by Cauchy–Riemann. So the lighting needs no finite differences.

Hue is arg ζ mapped onto a cyclic palette. The thin lines are level curves of log|ζ| (every 0.45) and of arg ζ (every π/6). The critical strip, its edges at σ = 0 and 1, and the critical line are drawn analytically in the fragment shader, with glow proportional to 1/(|ζ|² + c) at the zeros.

**Sparks.** About 6000 particles, advanced on the GPU with transform feedback, follow the normalised Newton flow ṡ = −ζ(s)/ζ′(s). Along this flow arg ζ stays constant and |ζ| decays exponentially, so every trajectory ends at a zero, or leaves the window.

**Zeros (CPU, double precision).** Euler–Maclaurin with N = ⌈0.4|t|⌉ + 16 and 6 Bernoulli terms. θ(t) comes from its Stirling series

  θ(t) ≈ (t/2) log(t/2πe) − π/8 + 1/(48t) + 7/(5760t³) + 31/(80640t⁵).

Z(t) is sampled every 0.02 for 9 < t ≤ 1000, in small slices between frames so the page never stalls. Each sign change is refined by 26 bisection steps, with N = ⌈0.6|t|⌉ + 16. The same samples, ζ(½ + it), feed the Thread view.

Checked against published values, this finds **649 zeros below t = 1000**, which matches the known N(1000) = 649. The errors are about 10⁻¹⁰: for example, γ₁ = 14.13472514167 against 14.13472514173, and γ₁₀₀ = 236.5242296658 against 236.5242296658. The smallest gap between consecutive zeros in this range is 0.31, far above the 0.02 sampling step, so no pair of zeros is missed.

**The live RH check.** The corner of the Landscape view shows two counts. The first is N(T) from the argument principle: arg ζ is tracked continuously along σ from 2.5 down to ½ at height T in 64 steps, then combined with θ(T). This counts every zero in the strip, *on or off the line*. The second is the number of sign changes of Z below T, which counts only zeros *on* the line. RH up to height T is exactly the statement that these two counts agree. They agree all the way to T = 1000. (For example, at T = 400 both give 202.)

This is the classic Riemann–Turing style of verification, in miniature. It's not a rigorous proof up to 1000, because it uses floating point and doesn't bound the arg step. But it is the right idea.

**Primes from zeros.** Start from von Mangoldt's explicit formula

  ψ₀(x) = x − Σ_ρ x^ρ/ρ − log 2π − ½ log(1 − x^(−2)).

Differentiate it, set x = eᵘ and multiply by e^(u/2). Assuming RH (ρ = ½ ± iγ), this gives

  Σ_n Λ(n)/√n · δ(u − log n) = e^(u/2) − Σ_{γ>0} 2 cos(γu) − (tiny terms from the trivial zeros).

Row K of the Primes terrain is therefore the truncated, tapered sum

  F_K(u) = −Σ_{k≤K} 2 (1 − γ_k²/γ_{K+1}²) cos(γ_k u),

for x = eᵘ ∈ [1.6, 45]. It's computed on the GPU from the zeros found above. The Riesz-type taper (1 − γ²/T²) tames the Gibbs ringing of a hard cut-off. As K grows, F_K converges, in the sense of distributions, to spikes at prime powers pᵐ of height log p / p^(m/2), sitting on a smooth −e^(u/2) background. That's why 2, 3, 5, 7 stand tall and 4, 8, 9, … are shorter.

**The counterexample slider.** It moves the first zero to β ≠ ½, which multiplies its wave by x^(β−½) = e^((β−½)u). For any β > ½ that wave eventually outgrows every other term. This is the mechanism behind ψ(x) − x = O(x^Θ log² x).

The slider is a hypothetical, and a simplified one. A real off-line zero would come paired with its mirror at 1 − β, whose wave decays instead. The page leaves that partner out.

### Rendering

- WebGL2 with float render targets (`EXT_color_buffer_float`).
- 4× MSAA HDR scene, then a 6-level dual-filter bloom and ACES-style tone mapping, with a little film grain.
- Meshes are generated from `gl_VertexID` and `gl_InstanceID`, so there are no vertex buffers. The landscape is about 220 × 1020 quads.
- Labels are HTML, projected each frame and skipped where they would overlap.
- Resolution drops automatically if frames run slow.
- It needs a WebGL2 browser with hardware acceleration: any current Chrome, Edge, Firefox or Safari.

### Limits

- Zeros are found only up to t = 1000. Beyond that, Euler–Maclaurin gets expensive, and a Riemann–Siegel or Odlyzko–Schönhage implementation would be the way to go.
- The surface stores ζ in half floats (about 3 significant digits). That is plenty for the picture, but the zero heights shown are the double-precision ones from the CPU.
- The Primes view uses the first 160 zeros, up to γ ≈ 334.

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
- B. Mazur & W. Stein, *Prime Numbers and the Riemann Hypothesis* (2016): the Primes view is the picture at the heart of this book.

## License

MIT. See [LICENSE](LICENSE).
