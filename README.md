# The Rayleigh Criterion — when two points become one

A two-page, dependency-free site about the **diffraction limit of resolution**.

- **`index.html`** — an interactive animation. Slide two point sources together and watch the dip between their Airy patterns fade; the Rayleigh criterion marks where it's about to vanish.
- **`derivation.html`** — the full derivation: Fraunhofer diffraction of a circular aperture, the Bessel function `J₁`, the Airy pattern, where the `1.22` comes from, and the 26% dip worked out by hand, with generated figures.

The two pages link to each other via a top nav.

![Preview of the animation sweeping two sources together and apart](preview.gif)

## What it shows

Two point sources seen through a circular aperture each blur into an **Airy pattern**. What lands on the detector is the *sum* of the two blurs, so telling them apart comes down to one question: **is there a dip between the peaks, or not?**

- **Wide separation** — a deep valley between two clear peaks → *resolvable*.
- **Rayleigh separation** — one pattern's peak sits on the other's first dark ring; a real dip of about **26%** remains → *just resolvable*.
- **Merged** — the valley fills in and the peaks fuse into one hump → *not resolvable*.

## The physics

Everything is computed live, no data baked in. The circular-aperture Airy pattern is

```
I(u) = [ 2·J₁(u) / u ]²
```

where `J₁` is the first-order Bessel function. Its first zero is at `u = 3.8317`, and `3.8317 / π = 1.2197 ≈ 1.22`, which is exactly the constant in `sin θ = 1.22 λ/D`. The `derivation.html` page walks through this in full.
