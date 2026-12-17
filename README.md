# Riemann zeta landscape

An interactive WebGL2 visualizer for the Riemann hypothesis: **https://lpizziniacofortinet.github.io/riemann/**

- **Landscape**: fly over log|ζ(s)| across the critical strip, coloured by phase. Each zero is a lit well on the critical line Re(s) = ½, and sparks follow the Newton flow into the zeros.
- **Thread**: ζ(½ + it) traced around an axis as t climbs; every crossing of the axis is a zero.
- **Primes**: one wave per zero; summing the first 160 makes peaks rise at the primes and prime powers. A slider pushes the first zero off the line (a made-up counterexample) to show what would break.

Everything is computed live, with no stored tables: ζ by Euler–Maclaurin on the GPU (phases reduced in double precision on the CPU), zeros up to t = 1000 found from sign changes of Hardy's Z function. Those are cross-checked against the argument principle, which counts every zero in the strip, on the line or off it.

One self-contained `index.html`, no build step and no libraries. Open it locally or serve the folder.

Controls: drag to orbit, scroll or pinch to zoom, double-click to reset, space to play or pause, arrow keys to step between zeros, 1–3 to switch views.
