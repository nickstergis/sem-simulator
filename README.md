# SEM Virtual Simulator — JEOL JSM-5900LV

An educational, physics-based simulator of a scanning electron microscope, built as a single self-contained HTML file. No framework, no build step, no server — open it and it runs.

**[▶ Live demo](https://nickstergis.github.io/sem-simulator/)**

![The simulator console and viewport](docs/console.jpg)

Diploma thesis, Laboratory of Electrotechnical Materials, Department of Electrical & Computer Engineering, Aristotle University of Thessaloniki, 2026. Supervisor: Prof. Georgios Litsardakis.

---

## Why

Operating a scanning electron microscope requires a strict sequence of steps, and a mistake can damage the specimen. More importantly, the tungsten filament is consumed every hour the instrument runs — it thins as it glows, like a lightbulb — so practice has a cost that never reaches zero.

This simulator lets a student make every mistake for free, then walk up to the real instrument knowing the procedure.

## What makes it different

An earlier simulator for the same instrument changed magnification by **cropping a single photograph**. That teaches the wrong lesson: cropping is empty magnification — pixels get bigger, no new detail appears.

Here, **every magnification step loads a separate real micrograph**, each acquired at that magnification with its own resolving power. Ten authentic micrographs of three laboratory specimens, with their original instrument metadata.

## Physics modelled

| Effect | Model |
| --- | --- |
| **Shot noise** | Inversely proportional to the square root of (beam current × dwell time) — the actual statistics of electron counting |
| **Beam current** | Proportional to the square of spot size, since current scales with beam cross-section |
| **Defocus** | Correct focus derived from working distance; the 5–48 mm selector range maps onto the 0–100 control |
| **Astigmatism** | Directional double image, with a target randomly drawn each session so the student corrects by eye rather than from memory |
| **Brightness** | Scales with accelerating voltage |
| **Operating sequence** | Five-state finite state machine (`off`, `on`, `vented`, `ready`, `htOn`) that locks each control until its prerequisite completes |

The optical constants are empirically tuned so the response is visible across the full range of each control. The model reproduces qualitative trends, not absolute physical quantities.

## A finding from the data

Checking the dataset for consistency, the product of magnification × field width comes out at **120.8 mm across all ten micrographs**, within 0.5% — over three specimens and two acquisition dates.

That is not a physical constant. It follows from the definition of magnification: screen length ÷ scanned length. The product *is* the reference frame width the manufacturer calibrates the magnification readout against. The simulator uses it to compute the on-screen scale bar.

## Technical notes

**No framework, by requirement.** The brief was double-click execution with no installation and no server. An early version was built in React and abandoned, because any framework brings a build step.

**The tainted canvas problem.** Noise has to be written pixel by pixel, but a canvas that has loaded a local image over `file://` is marked tainted and its pixels cannot be read back. The solution is a second off-screen canvas that never loads an image: noise is generated there and composited with `globalCompositeOperation = "overlay"`, which preserves mean brightness so the noise reads as grain rather than fog.

**Fast Gaussian noise.** Summing three uniform random numbers approximates a normal distribution (central limit theorem) with a standard deviation of 0.5. It is far cheaper than a proper Gaussian generator, and visually indistinguishable at 307,200 pixels per frame.

## Running it

Clone or download, then open `index.html`. That is the whole procedure.

```
index.html      interface, styles and all logic
images/         the ten micrographs
```

To try it in the browser without downloading anything, use the live demo link above.

## What it does not do

Stated plainly, because a teaching tool that pretends is worse than one that omits:

- No electron trajectory calculation
- No real depth of field modelling — the micrographs carry the instrument's actual depth of field, but it does not vary with the controls
- No charging effects
- No stage movement. This is deliberate: panning would require showing part of an image, which is the cropping this project rejected
- No low vacuum mode, no backscattered electron detector, no EDS
- The optical constants are empirical, and the tool has not yet been evaluated with students

## Credits

The micrographs and their metadata were provided by the **Laboratory of Electrotechnical Materials, Aristotle University of Thessaloniki**. All specimen imaging was carried out by the laboratory; this project's contribution is the verification, processing and integration of that material into the simulator.

Supervised by Prof. Georgios Litsardakis.

## Author

Nikolas Stergis — [GitHub](https://github.com/nickstergis) · [LinkedIn](https://linkedin.com/in/nikolas-stergis-695880266)
