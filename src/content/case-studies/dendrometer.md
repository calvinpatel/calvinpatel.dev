---
# The Dendrometer case study, at /projects/dendrometer. Its title, status, and
# links come from projects/dendrometer.md. An axon divider comes before each
# part from "What it does" on.
# Each number is joined to its word by a non-breaking space (U+00A0), so the
# two stay on one line (DESIGN.md, Type). Nothing is joined to "D1", "D2", or
# "3D", and a count followed by a verb ("1,395 match") stays plain.
# "p value" is joined the same way, both times, so the letter stays with its
# word.
project: dendrometer
lede: >-
  A Python toolkit that measures neuron reconstructions and checks its numbers
  against published ones.

parts:
  - id: the-problem
    heading: The problem
    blocks:
      - text: >-
          I traced striatal neurons by hand as an undergraduate, on the Yang Lab
          reconstruction team acknowledged in Park et al.
          (*Nature Neuroscience*, 2025). The finished reconstructions are
          public, and each one is a tree of 3D points. What a study compares is
          the numbers measured from those trees: how long the dendrites are,
          how often they branch, how far they reach.
      - text: >-
          Those numbers are easy to compute and hard to trust. A metric that is
          slightly wrong doesn't crash. It prints a plausible number. So I
          wanted a tool whose measurements could be checked against values
          someone else had published.

  - id: what-it-does
    heading: What it does
    blocks:
      - text: >-
          Dendrometer reads SWC files, the plain-text format reconstructions
          are shared in, into a validated, typed model, and reports problems
          per file instead of crashing. For each neuron it computes eight
          metrics (total length, stems, bifurcations, tips, branches, maximum
          branch order, and the longest path and straight-line distances from
          the soma) and a Sholl profile.
      - text: >-
          It runs on 2,465 medium spiny neuron reconstructions from the mouse
          striatum, published by Park et al. and archived on NeuroMorpho.Org.
          It checks its metrics against NeuroMorpho.Org's published
          measurements of every neuron, and against the lab's own table on two
          original files, then reproduces one analysis from the paper: the
          comparison of D1 and D2 medium spiny neurons.
      - text: >-
          Everything rebuilds from a fresh clone with three commands. The data
          is pinned as a snapshot with a SHA-256 manifest of 4,934 files, so
          development and tests never depend on a remote archive.
      - text: >-
          An API serves the metrics and morphologies, and a 3D viewer shows
          each neuron colored by branch order, with a Sholl-sphere overlay.
      - text: >-
          Built with Python, NumPy, SciPy, FastAPI, React, TypeScript, and
          Plotly.js, and shipped as one Docker image on Google Cloud Run.

  - id: the-hard-part
    heading: "The hard part: telling a bug from a difference in the data"
    blocks:
      - text: >-
          The obvious check wasn't available. Dendrometer's claim is that its
          measurements can be checked, and the natural reference is the lab's
          own table. But NeuroMorpho suspended scripted access to original
          files in November 2026, so the snapshot holds its standardized
          copies.
      - text: >-
          The copies weren't always the same reconstruction. Two neurons
          checked by hand had matched the lab's counts exactly. On the full
          run, 101 of 2,465 differed in at least one count. Each mismatch could
          be my bug or their file.
      - text: >-
          A second reference settled it. NeuroMorpho publishes its own
          measurements of those same files. Dendrometer matches them on all
          2,465 neurons, and NeuroMorpho's own counts show the same
          101 differences, 63 of them in one brain. A bug in my counting would
          have shown up against NeuroMorpho's numbers too. That puts the gap in
          the files, not the metrics.
      - text: >-
          I stopped judging what I couldn't judge fairly. The comparison
          against the lab's table is now reported, not passed or failed. The
          README gives the full table: for each count, between 96.47% and
          98.58% of neurons carry the lab's value. Two original files, checked
          separately, match the lab's table on all eight metrics.
        figure: comparisons
      - text: >-
          The reproduction follows the same rule: one failure, one cause. The
          statistics run first on the lab's own values (1,395 match), then end
          to end on Dendrometer's metrics (8 of 8 agree in direction and
          significance). The first step tests only the statistics code. Once
          it passes, a failure in the second can only come from the metrics or
          the files.
      - text: A reproduction is only as good as its account of what didn't match.
        emphasis: true

  - id: results
    heading: Results
    showResults: true
    blocks:
      - text: >-
          All seven metrics NeuroMorpho publishes match on every neuron: counts
          exactly, lengths and distances within 0.01%. NeuroMorpho publishes no
          tip count. On the two original files, all eight metrics match the
          lab's table, tips included.
      - text: >-
          The comparison is a one-way ANOVA of each feature by neuron type,
          with Bonferroni correction. Run on the lab's own table, the
          statistics match the paper's to three significant figures: all
          1,395 published values, which are the F statistic, p value, and
          adjusted p value for 31 features in 15 groups. The end-to-end run, on
          Dendrometer's own metrics for 1,870 neurons, agrees with the lab's
          values in direction and significance for all eight.
      - text: >-
          What the comparison says, as in the paper: D2 neurons are smaller
          than D1 neurons. Their dendrites reach about 8% less far from the
          soma and are about 6% shorter in total, and they have about 5% fewer
          stems. Bifurcations, branches, tips, and maximum branch order show no
          significant difference.
      - text: >-
          Dendrometer computes 8 of the study's 31 features and reproduces one
          comparison, D1 vs. D2. One neuron from that comparison is left out,
          because NeuroMorpho holds it as two reconstructions and neither
          matches the lab's row.
      - text: >-
          370 automated tests cover the code: 305 in Python, including
          Hypothesis property-based tests, and 65 in the viewer. CI runs on
          every push. 24 of the Python tests need the full dataset, so they run
          on my machine and skip in CI.

  - id: whats-next
    heading: What's next
    blocks:
      - text: >-
          The snapshot still holds NeuroMorpho's standardized files, not the
          lab's originals. The plan is to swap the originals in once a script
          can fetch them again. The code is on
          [GitHub](https://github.com/calvinpatel/dendrometer), the
          [live viewer](https://dendrometer.calvinpatel.dev) is online, and the
          paper is
          [Park et al. (2025)](https://doi.org/10.1038/s41593-025-02085-z).

# The comparisons figure, beside the hard part's fourth paragraph on desktop
# and right after it on phones. It leaves `reach` off: its phrases name
# comparisons, and no word in them reaches anywhere.
figures:
  comparisons:
    rows:
      - phrase: NeuroMorpho's measurements, same files
        reading: "All 2,465 neurons match. Judged: passed."
      - phrase: The lab's table, NeuroMorpho's files
        reading: "101 neurons differ in at least one count. Reported, not judged."
      - phrase: The lab's table, original files
        reading: "Both files checked match. Judged: passed."
    caption: A comparison is judged only when both sides measured the same file.

backLabel: Back to projects
---
