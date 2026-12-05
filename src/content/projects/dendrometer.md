---
# Dendrometer's row in the Projects section. "Acknowledged," never "credited,"
# so the line can't be read as authorship; the paper link lets a reader check
# that in one click. Every number traces to the master sheet's Done column
# (checked against Dendrometer's commit bb91f53 on Dec 2, 2026).
# Each number is joined to its word by a non-breaking space (U+00A0), so the
# two stay on one line (DESIGN.md, Type). "8 of 8" is joined the same way, on
# both sides of "of".
name: Dendrometer
order: 1
status: Live
description: >-
  I was on the Yang Lab reconstruction team acknowledged in Park et al.
  (*Nature Neuroscience*, 2025). Dendrometer is the Python toolkit I built to
  measure the team's finished reconstructions: it checks its metrics against
  published values, reproduces the paper's comparison of D1 and D2 medium spiny
  neurons, and serves the results through an API and a 3D viewer.

results:
  - value: "2,465"
    label: neurons match NeuroMorpho.Org's measurements
  - value: "1,395"
    label: published statistics reproduced
  - value: "8 of 8"
    label: D1 vs. D2 results reproduced end to end
  - value: "370"
    label: automated tests
measurementNote: >-
  All seven metrics NeuroMorpho publishes match on every neuron: counts exactly,
  lengths and distances within 0.01%. Run on the lab's own table, the statistics
  match the paper's to three significant figures. The end-to-end run, on
  Dendrometer's own metrics for 1,870 neurons, agrees with the lab's values in
  direction and significance for all eight. Dendrometer computes 8 of the
  study's 31 features.

links:
  # spokenName: the link's name for a screen reader in the Projects section.
  # NotePilot's row has a "Read the case study", a "Live demo", and a "GitHub"
  # link too, and Contact has a "GitHub", and a list of the page's links can't
  # tell two with one name apart.
  - label: Read the case study
    spokenName: "Read the case study: Dendrometer"
    href: /projects/dendrometer
  - label: Live demo
    spokenName: "Live demo: Dendrometer"
    href: https://dendrometer.calvinpatel.dev
  - label: GitHub
    spokenName: "GitHub: Dendrometer's code"
    href: https://github.com/calvinpatel/dendrometer
  - label: The paper
    href: https://doi.org/10.1038/s41593-025-02085-z
---
