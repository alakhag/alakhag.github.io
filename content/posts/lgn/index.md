---
title: "LGN: Rebuilding Layered Clothing from One Photo"
date: 2026-12-08
url: /posts/lgn/
summary: "A shirt under an open jacket, over trousers. Most single-image methods rebuild one layer of clothing, or several layers that pass through each other. Layered-Garment Net rebuilds each layer separately and keeps the outer ones outside."
tags:
    - research
    - 3d-vision
    - humans-and-garments
---
{{< katex >}}

{{< figure src="featured.png" alt="A reconstructed person in a shirt, jacket and trousers, with the three garments shown separately beside them" caption="LGN rebuilds each garment as its own 3D layer: the shirt, the open jacket over it, and the trousers." >}}

Look at a photo of someone in a shirt with an open jacket over it. You know without thinking that there are two garments, that the jacket sits outside the shirt, and that the shirt carries on under the jacket where you can't see it.

Most methods that rebuild a clothed person from one image don't know any of that. Some produce a single surface: body and clothes fused into one shell, so you can't take the jacket off. Others produce several garments, but nothing stops the shirt from poking through the jacket, or the jacket from sinking into the body.

[Layered-Garment Net (LGN)](/research/lgn/) is my paper on fixing this, with Jikai Wang, Steven Hogue, Saifeng Ni, Madhukar Budagavi and Xiaohu Guo. It was a collaboration with Samsung Research America and was published at ACCV 2022. As far as we know, it was the first method to rebuild multiple intersection-free garment layers on a body from a single image. This post covers the problem, the idea and the results, without all of the paper's detail.

## Why layers are hard

A single image shows only the outermost thing at each pixel. Wherever the jacket covers the shirt, there are no pixels of shirt at all. The method has to guess the hidden part, and it has to guess it *inside* the jacket.

Implicit surfaces make this both easier and harder. LGN represents each garment, and the body, as a **signed distance function** (SDF): for any 3D point $p$, $s_i(p)$ is the distance to surface $i$, negative inside and positive outside. The surface is wherever $s_i(p) = 0$. SDFs handle any topology, which matters for clothes with sleeves, collars and openings. But each layer's SDF is predicted on its own, and two independent predictions have no reason to respect each other.

There's a second catch. A garment is an open surface (a jacket has a front opening, sleeves have cuffs), while an SDF naturally describes a closed, watertight shape. So you need some way to say where a layer actually exists.

## The idea: say where each layer is, then make the outer one stay outside

### Layers, from the body out

LGN treats a clothed person as a stack of layers, numbered from the inside out:

- **Layer 0 is the body.** In the training data it is a SMPL body under the clothes; the network predicts it as an SDF, the same way it predicts the garments. The body is a closed surface with no openings, so it needs no indication field: its GIF is 1 everywhere by definition.
- **Layers 1 to N are garments**, ordered inner to outer: a shirt is layer 1, a jacket over it is layer 2. The order (what covers what) is given with the input image.

Every layer has to stay outside the layers beneath it, and that includes the body, so no garment sinks into skin. The same rule covers garment against garment and garment against body.

### Two fields per garment

LGN predicts two fields for each garment layer $i \ge 1$:

- **An SDF $s_i(p)$**: the shape, as a closed watertight surface.
- **A garment indication field (GIF) $h_i(p)$**: which parts of that closed surface are real garment, and which are caps over openings that need to be cut away.

Both come from one tool: the **generalized winding number**.

### Winding numbers for open garments

For a closed surface, the winding number $W(p)$ is 1 for points inside and 0 for points outside. The generalized winding number (Jacobson et al., 2013) extends this to surfaces with holes, which is exactly what a garment is. It measures how much of the view around $p$ the surface covers, with sign, so it changes smoothly where the surface is missing:

- Inside the garment, $W(p) > 0.5$, and it grows deeper inside.
- Across the openings (neck, cuffs, waist, an open jacket front), $W(p) = 0.5$.
- Outside, $W(p) < 0.5$, and it drops to $W(p) \le 0$ far away.

That gives LGN both fields from one quantity. The **watertight shape** is the level set $W(p) - 0.5 = 0$: it follows the cloth and closes each opening with a cap. Marching cubes on this occupancy gives a closed mesh, and the training SDF $s_i$ is computed from it.

The **GIF** marks the band around the openings, where $W$ sits between 0 and 0.75:

$$
\hat{h}(p) = \tfrac{1}{2}\Big(\operatorname{sign}\big[\,W(p)\,\big(W(p) - 0.75\big) - \delta\,\big] + 1\Big)
$$

The product $W(W - 0.75)$ is negative only when $0 < W < 0.75$, which includes the caps at $W = 0.5$. There $\hat{h} = 0$. Deep inside ($W > 0.75$) and far outside ($W \le 0$) it is positive, so $\hat{h} = 1$. The small $\delta = 0.01$ tightens that bound so it doesn't spill onto a nearby body surface. The network learns to predict $h_i$ from the image. At inference, mesh triangles whose vertices disagree on the GIF's sign are cut by interpolating the GIF along their edges, which removes the caps and leaves the open garment.

{{< figure src="winding-gif.png" alt="Three panels: the winding number field of an open jacket curve, the watertight jacket at W = 0.5 with a cap across the opening, and the garment indication field with the cap trimmed away" caption="A 2D version of the pipeline, from the code below. (a) The winding number of an open jacket: about 1 inside, 0.5 across the opening, below 0 far outside. (b) Its 0.5 level set is a watertight jacket, with a cap over the opening. (c) The GIF is 0 around the opening, so trimming there leaves the open jacket." >}}

### The covering rule

With both fields, the covering rule can be stated exactly. If layer $j$ covers layer $i$ (the jacket covers the shirt), then wherever both garments exist, the jacket's surface must be further out. In SDF terms, a point just outside the shirt should still be inside the jacket:

$$
s_j(p) < s_i(p) \quad \text{wherever } h_i(p) \text{ and } h_j(p) \text{ are both on}
$$

The GIF is what makes this rule usable. Without it, the rule would apply everywhere, and the jacket could never have an open front, because the closed shirt would force it shut.

During training, a **covering loss** penalizes every point that breaks the rule, weighted by both GIFs so it only counts where the layers overlap:

$$
\mathcal{L}_{\text{cov}}(p) = \sum_{j} \sum_{i \in C(j)} h_j(p)\, h_i(p) \Big[ \max\big(s_j(p) - s_i(p),\, 0\big) + \lambda \big(s_j(p) - s_i(p)\big)^2 \Big]
$$

$C(j)$ is the set of layers that layer $j$ covers, and $\lambda = 0.2$. Because the body is layer 0 and its GIF is always 1, the body counts as covered by every garment, and the same loss keeps every garment off the skin.

The loss pushes the network toward correct layering, but it doesn't guarantee it. So at inference LGN also enforces the rule directly: wherever both GIFs are on and $s_j > s_i - \epsilon$, it sets $s_j = s_i - \epsilon$.

## The network

{{< figure src="/research/lgn/method.jpg" alt="LGN pipeline: garment segmentation, masks, pixel-aligned implicit SDF and garment indication field networks, and layer-wise reconstruction" caption="The LGN pipeline: segmentation and masks, then pixel-aligned networks for each layer's SDF and GIF, then layer-wise reconstruction." >}}

The input is a near-front-facing photo of a person. LGN first segments it into garments, completes each garment's mask (including the parts hidden under outer layers), and predicts front and back normal maps.

Two image encoders, one for SDFs and one for GIFs, turn these into feature maps. The architecture follows PIFu: to query a 3D point, project it onto the image, read the features at that pixel, and pass them with the point's depth to a small decoder. Each garment category (shirt, pants, coat, skirt, dress) has its own SDF and GIF decoders, and the body (layer 0) has only an SDF decoder, since there is no GIF to predict for it.

The training data was built from 140 scanned human models, with garments separated, cleaned of intersections, and recombined into about 12,000 multi-layer outfits on a body in seven poses.

## A toy version on a 2D slice

Here is the whole pipeline on a horizontal 2D slice through a torso. Working in 2D keeps the code short and lets every field be drawn as a flat picture. Nothing changes in 3D except two pieces: the winding number becomes the solid angle the garment's triangles cover, divided by $4\pi$, and marching squares becomes marching cubes. The slice has three layers:

- **Layer 0, the body:** a circle of radius 10 cm. It only needs an SDF, and its GIF is 1 everywhere.
- **Layer 1, the shirt:** radius 12 cm, open 20 degrees at the collar.
- **Layer 2, the jacket:** open at the front (a 60-degree zip opening). Its predicted shape sinks to 11.5 cm at the back, inside the shirt.

Both garments get their SDF and GIF from their winding numbers, as in the paper. In 2D, the generalized winding number is just the signed angle the curve sweeps around a point, divided by $2\pi$. The covering rule then runs from the inside out: shirt over body, jacket over shirt, jacket over body.

```python
import numpy as np
from skimage import measure

# A horizontal 2D slice through a torso, in cm. Front of the body is +x.
# (In 3D: winding number = solid angle / 4pi, and marching cubes instead of marching squares.)
n = 501
xs = np.linspace(-20, 20, n)
X, Y = np.meshgrid(xs, xs)
P = np.stack([X, Y], -1)

def winding_number(p, curve):
    """Generalized winding number at points p: signed angle the curve sweeps around p, / 2pi."""
    a, b = curve[:-1] - p[:, None], curve[1:] - p[:, None]
    cross = a[..., 0] * b[..., 1] - a[..., 1] * b[..., 0]
    return np.arctan2(cross, (a * b).sum(-1)).sum(-1) / (2 * np.pi)

def signed_distance(occ):
    """Distance to the occupancy's 0-level set, negative inside."""
    pts = np.concatenate(measure.find_contours(occ, 0.0))
    pts = xs[0] + pts[:, ::-1] * (xs[1] - xs[0])
    d = np.array([np.hypot(*(row[:, None] - pts).T).T.min(1) for row in P])
    return np.where(occ > 0, -d, d)

def gif(W, delta=0.01):
    """Garment indication field, Eq. 3 of the paper: 0 where 0 < W < 0.75 (around openings)."""
    return (np.sign(W * (W - 0.75) - delta) + 1) * 0.5

def garment_layer(curve):
    """A garment's two fields, both from its winding number: watertight SDF (W - 0.5) and GIF."""
    W = np.array([winding_number(row, curve) for row in P])
    return signed_distance(W - 0.5), gif(W), W

def arc(r_of_t, deg_from, deg_to, k=400):
    t = np.radians(np.linspace(deg_from, deg_to, k))
    r = r_of_t(t)
    return np.stack([r * np.cos(t), r * np.sin(t)], -1)

# Layer 0: the body. Closed, so it needs only an SDF; its GIF is 1 everywhere by definition.
s_body = np.hypot(X, Y) - 10.0
gif_body = np.ones_like(s_body)

# Layer 1: the shirt, open 20 degrees at the collar. Its GIF comes from its winding number.
shirt = arc(lambda t: 12.0 + 0 * t, 10, 350)
s_shirt, gif_shirt, W_shirt = garment_layer(shirt)

# Layer 2: the jacket. An OPEN curve, missing the front 60 degrees (the open zip).
# Its predicted shape sinks to 11.5 cm at the back, inside the shirt.
jacket = arc(lambda t: 13.0 - 1.5 * np.cos(2 * t), 30, 330)
s_jacket, gif_jacket, W = garment_layer(jacket)

# Covering rule at inference: wherever both layers exist, the outer SDF stays below the inner one
def cover(s_out, h_out, s_in, h_in, eps=0.1):
    fix = (h_out * h_in > 0) & (s_out > s_in - eps)
    return np.where(fix, s_in - eps, s_out)

s_shirt_fixed = cover(s_shirt, gif_shirt, s_body, gif_body)              # shirt over body
s_fixed = cover(s_jacket, gif_jacket, s_shirt_fixed, gif_shirt)          # jacket over shirt
s_fixed = cover(s_fixed, gif_jacket, s_body, gif_body)                   # jacket over body

def trimmed_surface(s, gif):
    """Marching squares on the SDF, then keep only the part where the GIF says the garment exists."""
    out = []
    for c in measure.find_contours(s, 0.0):
        g = gif[np.round(c[:, 0]).astype(int), np.round(c[:, 1]).astype(int)]
        out.append(xs[0] + c[g > 0.5][:, ::-1] * (xs[1] - xs[0]))
    return np.concatenate(out)

def penetration(curve, radius=12.0):
    """How far a surface sinks inside a circle of the given radius, in cm."""
    return max(0.0, radius - np.hypot(curve[:, 0], curve[:, 1]).min())

if __name__ == "__main__":
    before, after = trimmed_surface(s_jacket, gif_jacket), trimmed_surface(s_fixed, gif_jacket)
    print("jacket W far outside: %.2f, inside: %.2f, mid-opening: %.2f" % (
        W[250, 0], W[250, 250], W[250, np.argmin(abs(xs - 11.0))]))
    print("jacket into shirt before: %.2f cm" % penetration(before))
    print("jacket into shirt after:  %.2f cm" % penetration(after))
```

The jacket's winding number is 0.83 at the center of the torso (the missing front takes away about a sixth), 0.48 in the middle of its opening, and −0.06 far outside. Before the covering rule, the jacket sinks 0.53 cm into the shirt at the back. After it, 0.00 cm. Replacing the jacket's SDF with the shirt's, minus $\epsilon$, moves the jacket's surface outward only where it had sunk in. The GIFs keep both openings open: the rule never runs there, so the shirt shows through the jacket's front, and the body shows at the shirt's collar. (The paper uses $\epsilon = 10^{-3}$ in its normalized units; I used 1 mm here so the gap is easy to see.)

{{< figure src="covering.png" alt="Two panels showing body, shirt and jacket slices: the jacket sinking inside the shirt at the back, highlighted in red, and the same jacket after the covering rule, lying just outside the shirt" caption="The covering rule on the toy example, with the body as layer 0. Left: the predicted jacket sinks 0.53 cm into the shirt (red). Right: after the rule, it lies just outside, and both openings stay open." >}}

## Results

The clearest result is penetration: how deep one layer sinks into another. On five test images, SMPLicit (an implicit garment model) produced penetrations of 1.7 to 32.7 cm. LGN's were 0 to 0.34 cm.

| Image | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| SMPLicit (cm) | 12.9 | 32.7 | 1.67 | 21.3 | 18.3 |
| **LGN (cm)** | **0.34** | **0** | **0** | **0.16** | **0** |

{{< figure src="/research/lgn/comparison.jpg" alt="Two input photos with reconstructions by BCNet, SMPLicit and LGN" caption="LGN keeps the inner shirt under the jacket without the layers passing through each other. BCNet cannot model a jacket over a shirt." >}}

On garment accuracy (point-to-surface distance) the picture is more mixed. LGN was best on the Digital Wardrobe dataset (9.09 cm against 9.12 for SMPLicit and 9.75 for BCNet), but only by a small margin. On SIZER, BCNet did better (3.84 against LGN's 4.04), helped by the fact that it assumes exactly two layers, which matches that dataset. On full-body accuracy, PIFuHD and BCNet both beat LGN, because LGN put its effort into the garments, not the body underneath.

{{< figure src="/research/lgn/multiview.jpg" alt="Three input photos and multi-view reconstructions by LGN, SMPLicit and BCNet" caption="Multi-view reconstructions on three people: LGN (left), SMPLicit (middle), BCNet (right)." >}}

## Limitations

- The layer order (what covers what) is given with the input image, not inferred.
- It covers five garment categories, and misses details like pockets, hoods and collars.
- Poses with limbs close to the body are hard.
- It rebuilds shape only, without color or texture.

## Why it matters

Clothes come in layers, and anything downstream that treats them as separate objects needs them separate in 3D. Virtual try-on is one example. Cloth simulation and animation need that too, and so does swapping one garment while keeping the rest. A fused shell can't do any of that, and intersecting layers break physics simulation immediately. The broader lesson I took from LGN is that a relationship between parts of a scene, here "this layer is outside that one", can be stated as a simple inequality on implicit fields and enforced directly, as long as you also know where each part exists.

## Talk

{{< youtubeLite id="p5t40mSCwZU" >}}

## Links

- Paper: [ACCV 2022 (open access)](https://openaccess.thecvf.com/content/ACCV2022/html/Aggarwal_Layered-Garment_Net_Generating_Multiple_Implicit_Garment_Layers_from_a_Single_ACCV_2022_paper.html) · [PDF](https://openaccess.thecvf.com/content/ACCV2022/papers/Aggarwal_Layered-Garment_Net_Generating_Multiple_Implicit_Garment_Layers_from_a_Single_ACCV_2022_paper.pdf)
- Code: [github.com/alakhag/lgn](https://github.com/alakhag/lgn)
- Talk: [YouTube](https://youtu.be/p5t40mSCwZU)
- Project page: [Layered-Garment Net](/research/lgn/)

*Previously: [Intrinsics and extrinsics](/posts/intrinsics-extrinsics/). Next week: Foundations of 3D Vision, Part 4: lens distortion and calibration.*
