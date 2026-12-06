# Validation of the 34-slide presentation

Headless Chrome 157 rendered all 34 slides with Plotly 2.35.2 and MathJax 3.2.2. The browser checks found zero JavaScript or MathJax errors, missing images, unrendered plots, or checked content outside the slide bounds. The new results slides were checked for internal overlap and inspected at 1280 × 720. A physical projector was unavailable.

The checks covered keyboard navigation, fullscreen, synchronized speaker notes, the simplex click, tree tracing, 22 sliders, the square-root transformation layers and both directions of all six TN construction toggles. The print run froze 13 plots and produced 34 pages.

The six-row detection table contains 36 values checked against Tables 1 and 4 of PUBLICATION_REVIEW.pdf and RESULTS_REPORT.md. The conditional-mean table and probability-MSE table contain ten values checked against the manuscript snapshot and ZERO_PROBABILITY_RESULTS_REPORT.md. The detection study uses 400 trees and Structural K uses 1,000. Both use 40 paired replications.

The [Chrome validator](validate_talk.cjs) runs from the repository root.
