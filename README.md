# Robotic WEEE Disassembly

Project page for the article **"An Intelligent and Highly Autonomous Robotic Cell for Electronic Waste Dismantling and Extraction of REE-Bearing Components: A Hoverboard Case Study"**, published in *Results in Engineering* (2026).

**[Project page](https://unaigranados.github.io/weee-disassembly/)** · **[Paper](https://doi.org/10.1016/j.rineng.2026.114310)** · **[Video](https://www.youtube.com/watch?v=fHXQbKWBVE0)** · **[BibTeX](#citation)**

<p align="center">
  <a href="https://unaigranados.github.io/weee-disassembly/">
    <img src="fig/hero.jpg" alt="Stäubli industrial arm drilling into a hoverboard held by pneumatic clamps inside the robotic disassembly cell at CEIT" width="520">
  </a>
</p>

## Authors

[Unai Granados](https://unaigranados.github.io/)<sup>a,b,†</sup>, [Frank A. Ricardo](https://sites.google.com/view/faricardo/home)<sup>a,b,†,\*</sup>, [Axier Ugartemendia](https://orcid.org/0000-0003-2924-6808)<sup>a</sup>, [Imanol Puy](https://orcid.org/0009-0001-2760-3034)<sup>a</sup>, [Emilio Sanchez](https://orcid.org/0000-0001-9387-9437)<sup>a,b</sup>, [Diego Borro](https://sites.google.com/site/dborro)<sup>a,b,c</sup>

<sup>a</sup> CEIT – Basque Research and Technology Alliance (BRTA), San Sebastián, Spain<br>
<sup>b</sup> Universidad de Navarra, Tecnun, San Sebastián, Spain<br>
<sup>c</sup> Institute of Data Science and Artificial Intelligence (DATAI), University of Navarra, Pamplona, Spain<br>
<sup>†</sup> Equal contribution · <sup>\*</sup> Corresponding author

## Overview

A single robotic cell dismantles an end-of-life hoverboard down to the rotor that holds its rare-earth (NdFeB) magnets. It combines:

- **Active perception:** YOLOv8-X detection, zero-shot segmentation with SAM, SmartScan pose planning and Next-Best-View refinement.
- **Force-controlled manipulation:** adaptive drilling, unscrewing with spiral search, and part handling.
- **Automatic tool changing:** grippers, vacuum, drill and screwdriver.
- **State verification:** an EfficientNet-B0 classifier checked with explainable AI methods.
- **Human-robot collaboration:** an operator cuts the battery cables and helps when a task fails.

![Exploded view of a hoverboard: cover, PCB, battery, wheel, stator, rotor and magnets](fig/components.jpg)

## Key results

| Result | Value |
| --- | --- |
| Success rate on most individual tasks | > 90% |
| Screw localization, SmartScan + NBV | 98.4% (122/124) |
| Rotor–stator separation, all wheels | 84.6% (N = 117) |
| — circular / toothed / rubber-lined hubs | 91.4% / 70.8% / 66.7% |
| Cycle time per half-unit, robotic cell | ≈ 12–14 min |
| Cycle time per half-unit, industrial manual | ≈ 8 min |
| Magnetic retention force overcome | 150–260 N |
| NdFeB magnets per hoverboard | 698 g |

The complete sequence was run end to end on one hoverboard half. It finished successfully with two collaborative recoveries, both after failed screw drilling, plus the planned cable cut. This is a single run, not a reliability statistic.

Proof-of-concept tests on five hard disk drives (≈ 4 min each) and five electric scooters (≈ 7 min each) suggest that the approach can be applied to other products, although broader validation is required.

## Videos

| Video | Content |
| --- | --- |
| [Complete hoverboard disassembly](https://www.youtube.com/watch?v=fHXQbKWBVE0) | Full sequence, from cover to rotor–stator separation |
| [HDD disassembly](https://www.youtube.com/watch?v=j4Z7ifn6Ucg) | Magnet recovery from a hard drive |
| [Electric scooter disassembly](https://www.youtube.com/watch?v=TKFfVsCsdZk) | Battery pack extraction |
| [Unscrewing four types of screws](https://www.youtube.com/watch?v=N3x_4yyNOKg) | Force-controlled screwdriver on a hoverboard |
| [Allen unscrewing](https://www.youtube.com/watch?v=ek4KX0eFVnA) | Vision-guided spiral search and unscrewing |
| [Collaborative drilling recovery](https://www.youtube.com/watch?v=k-50aK8ZCqQ) | Operator realigns the drill in admittance mode |
| [Manual baseline](https://www.youtube.com/watch?v=_T9zgjIwcMU&t=2s) | Hand-tool time study at CEIT |

## About this repository

This repository contains the project website, not the robot's control or perception code. The site is a static page with no build step or dependencies to install:

```text
index.html   Page content, styles and scripts
fig/         Figures, video thumbnails and logos
```

To preview it locally, run this from the repository root and open <http://localhost:8000>:

```bash
python3 -m http.server 8000
```

The per-task results shown in the "Pipeline" section are stored in the `S` array inside the script at the end of `index.html`.

## Related publications

1. I. Díaz et al., "Robotic system for automated disassembly of electronic waste: Unscrewing," *Robotics and Computer-Integrated Manufacturing*, vol. 95, 103032, 2025. [DOI](https://doi.org/10.1016/j.rcim.2025.103032)
2. U. Granados et al., "Comparative analysis of force control strategies to reduce impact and rebound in industrial robotic arms for stable contact in manufacturing disassembly," *Robotics and Autonomous Systems*, vol. 201, 105468, 2026. [DOI](https://doi.org/10.1016/j.robot.2026.105468)
3. U. Granados et al., "Optimizing contact-guided search for robotic screw unfastening under position uncertainty in electronic waste dismantling," *Journal of Manufacturing Systems*, vol. 88, pp. 392–404, 2026. [DOI](https://doi.org/10.1016/j.jmsy.2026.06.012)
4. F. A. Ricardo et al., "Robotic system for automated disassembly of electronic waste: Vision-based peg-in-hole for recessed screws," *Robotics and Computer-Integrated Manufacturing*, vol. 100, 103270, 2026. [DOI](https://doi.org/10.1016/j.rcim.2026.103270)
5. C. O. Igah et al., "An evaluation pipeline for assessing the effectiveness of eXplainable AI methods on CNN-based image classification models," *Neurocomputing*, vol. 708, 135237, 2027. [DOI](https://doi.org/10.1016/j.neucom.2026.135237)

## Citation

```bibtex
@article{granados2026robotic,
  title   = {An Intelligent and Highly Autonomous Robotic Cell for
             Electronic Waste Dismantling and Extraction of
             REE-Bearing Components: A Hoverboard Case Study},
  author  = {Unai Granados and Frank A. Ricardo and Axier Ugartemendia and Imanol Puy and Emilio Sanchez and Diego Borro},
  journal = {Results in Engineering},
  volume  = {32},
  pages   = {114310},
  year    = {2026},
  doi     = {10.1016/j.rineng.2026.114310}
}
```

## Acknowledgements

This work was supported by:

- **REEPRODUCE:** European Union, Grant Agreement Nº 101057733
- **FABRICARE:** European Union and CDTI, CER-20231003
- **EKOMUGI:** Basque Government, ZE-2023/00015
- **KIDEBOT:** Basque Government, KK-2026/00084

We thank **Indumetal Recycling** for providing all the experimental materials and for their support and expertise throughout the project.

## License

The article and the figures reproduced from it are published open access under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
