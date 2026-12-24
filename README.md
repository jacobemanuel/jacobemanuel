<!-- Audience: external -->
# Jakub Majewski

I’m a software engineer in Munich. I lead the technical work on an XR app for car designers. I’ve also built a dental scan viewer for Apple Vision Pro and created LEKS, a local search engine for coding agents.

At TUM, I study how to keep large 3D scans sharp as you move through them. I work with [Qing Cheng](https://cvg.cit.tum.de/members/cheq) at [Prof. Daniel Cremers’ Chair of Computer Vision and Artificial Intelligence](https://cvg.cit.tum.de/members/cremers).

**[majewski.studio](https://majewski.studio/)** · [LinkedIn](https://www.linkedin.com/in/majewski-studio) · [contact@majewski.studio](mailto:contact@majewski.studio)

## Selected work

### [Large-scale Gaussian Splatting for XR](https://github.com/jacobemanuel/large-scale-gaussian-splatting)

At 90 Hz, a headset has about 11 milliseconds to draw a frame. As you move through a scan, what should it draw now, what can wait, and how much detail can it keep?

I captured [Bismarck Tower](https://superspl.at/scene/77398c1a), [Leukerbad](https://superspl.at/scene/5fceed98) and [TUM’s main campus](https://superspl.at/scene/193ca7e8) with TUM-XR. Together, the scans contain **91.9 million splats**. I held the number of visible splats constant and changed which ones I drew. GPU time varied by up to **10.55×**. I built a model that predicted GPU time more accurately than splat count alone on all nine public scenes I tested.

[Look at the stove knobs.](https://majewski.studio/#p9-scale) Drawing more of the model with fewer pixels made them easier to see. Across 35 fixed views of five smaller scenes, the median changes were **4.83× as many splats per eye** and **12% less GPU time per frame**. [See where it took longer](https://jacobemanuel.github.io/large-scale-gaussian-splatting/#flowers).

### [receptionOS Visualizer](https://github.com/jacobemanuel/receptionos-visualizer-portfolio)

I took an offline dental scan viewer from proof of concept to delivery for [receptionOS](https://receptionos.com/). A dentist can slide a window across a face scan to see where the tooth roots sit in the jaw. The viewer runs entirely on Apple Vision Pro and reaches **over 70 fps** with seven models loaded.

[Watch it on the headset](https://majewski.studio/#p2) · [Read the shader](https://github.com/jacobemanuel/receptionos-visualizer-portfolio/blob/main/code/cross-section/Window.hlsl) · [Reproduce the precision test](https://github.com/jacobemanuel/receptionos-visualizer-portfolio/blob/main/code/cross-section/precision.md#reproduce-the-comparison)

### [From CAD to 3D Gaussian Splats](https://github.com/jacobemanuel/gaussian-splatting-vision-pro)

I rendered five CAD models from 150 angles each in Blender, trained 470 splat models and wrote a NumPy renderer to measure image quality. In an offline comparison on one object’s training views, one variant used **75% fewer splats** for similar image quality with base colour alone. I added GPU timing to MetalSplatter. With eight copies on Apple Vision Pro, the smaller model held **100 Hz** while the other ran at **72 to 75 Hz**.

[Camera rig and tests](https://github.com/jacobemanuel/gaussian-splatting-vision-pro/tree/main/code/view-rig) · [My timing patch](https://github.com/scier/MetalSplatter/pull/73)

### [Automotive XR](https://github.com/jacobemanuel/automotive-spatial-visualization-portfolio)

A colleague and I took over a prototype for reviewing car interiors on Apple Vision Pro. A designer sits in a real seat and can try different interiors without getting up. I lead the technical work, prototyped the next architecture and now oversee its implementation by an external team. [How I rendered a different reflection for each eye](https://github.com/jacobemanuel/automotive-spatial-visualization-portfolio#stereo-mirrors-without-planar-reflections).

### [Automotive content pipeline](https://github.com/jacobemanuel/automotive-content-pipeline-portfolio)

I took over the team’s Blender add-on and released eight updates. My tools simplify the geometry of a car interior while keeping details like the stitching on the seats at the right scale. One interior went from about **2.62 million to 0.94 million triangles**. [See the before-and-after measurements](https://github.com/jacobemanuel/automotive-content-pipeline-portfolio#measuring-the-result).

### [LEKS](https://github.com/jacobemanuel/leks)

I built a local search engine that helps coding agents tell which project decisions still apply. In a test on my research notes, Claude Code answered **89 of 100 questions** correctly with LEKS 3.0 and 75 without it. The sessions cost 15% less over three simulated workdays.

I also published a [benchmark with 695 questions about Python proposals](https://github.com/jacobemanuel/leks/blob/main/docs/benchmark.md). LEKS 3.1 found the right proposal in its first five results **93.4%** of the time. The closest alternative I tested, qmd, reached 86.5%. [Compare the search tools](https://github.com/jacobemanuel/leks/blob/main/docs/comparison.md).

### [Probabilistic building energy prediction](https://github.com/jacobemanuel/building-energy-gpr)

I compared three models on 768 simulated building designs. A random forest gave the best heating estimates and a Gaussian process gave the best cooling estimates. I also checked how often the true value fell inside the Gaussian process’s 90% prediction interval. It did for 91.6% of cooling loads and 96.1% of heating loads on the [fixed test set](https://github.com/jacobemanuel/building-energy-gpr#results-on-the-fixed-split).

### [AI Study Buddy](https://github.com/jacobemanuel/ai-study-buddy)

I led product and engineering in a team of five at TUM and built the [study platform](https://github.com/jacobemanuel/ai-study-buddy/tree/main/platform). We compared a text tutor with a speaking avatar in a study with 30 participants. I linked each conversation to the participant’s test results and built a dashboard for reviewing sessions. [Study results](https://github.com/jacobemanuel/ai-study-buddy#research-question).

### [XR safety training for industry](https://github.com/jacobemanuel/xr-safety-training-framework)

At Linde Engineering, I helped build 12 VR training modules for industrial plants. At Gdańsk University of Technology, I surveyed 44 industry professionals and interviewed three members of the academy team. My [thesis on designing VR training](https://majewski.studio/assets/xr-training-portfolio.pdf) won the [faculty’s award for the best master’s thesis of 2024](https://majewski.studio/assets/award-2024.pdf).

## About

I’m studying Management & Technology at the Technical University of Munich, specialising in Computer Engineering. I completed my first master’s in Management at Gdańsk University of Technology, graduating with distinction.

As Head of Strategic Development at [TUM-XR](https://tum-xr.com/), I pitch projects to industry partners, choose team leads and review what each team delivers. I’m restructuring the programme so students can work with TUM faculty on theses and joint research. I’m also a Senior Associate at [XR Association Munich e.V.](https://www.linkedin.com/company/xrmunich/).

## Research and publications

- **In preparation at TUM** · Two papers with Qing Cheng on [training splats from CAD models](https://github.com/jacobemanuel/gaussian-splatting-vision-pro) and [rendering large scenes on a standalone headset](https://github.com/jacobemanuel/large-scale-gaussian-splatting).
- **2023** · Jakub Majewski and Krzysztof Leja. [New challenges, new solutions: How does an IT company navigate in the VUCA era?](https://doi.org/10.15219/em100.1614) *e-mentor* 3(100), 43–50. In Polish.

## Tools

- **Languages:** Python, C#, Swift
- **XR and 3D:** Unity, OpenXR, RealityKit, PolySpatial, SwiftUI, Metal, Blender, Unity Asset Transformer (Pixyz)
- **Machine learning:** PyTorch, NumPy, scikit-learn, local embedding and reranker models
- **GPU and cloud:** OpenSplat (CUDA, LibTorch), Google Cloud
