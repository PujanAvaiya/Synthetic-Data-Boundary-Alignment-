# Generative Class Geometry and Classifier Boundary Prediction

Can the geometry of independently fitted class distributions tell us where an unknown classifier places its decision boundary before we query it?

This project investigates a decision-only setting in which the classifier returns predicted labels. The initial study uses synthetic two-moons data and independently fitted class Gaussian mixture densities. The class contrast provides a candidate crossing direction and a local approximation to the class ambiguity surface. Label queries verify proposed crossings.

## Mathematical idea

Let h(x) denote the calibrated contrast between class energies. Along a fixed direction v, the first-order approximation is h(x) + t ∇h(x)ᵀv. The second-order approximation adds (t²/2) vᵀ∇²h(x)v. Solving the respective local equations provides candidate crossing distances, which can be checked using predicted labels.

The proposed next step is to investigate whether audited local Hessians can be reused and whether the resulting predictions remain informative on image datasets.

## Preliminary two-moons results

The research proposal records an experiment on 120 shared, correctly classified source points, comparing first-order and exact second-order predictions for three independently trained classifier families. The query budget was 28 per image.

| Classifier | Closer verified crossing with second order | Median radial error, first → second order | Mean queries, first → second order |
| --- | ---: | ---: | ---: |
| Tanh MLP | 89/120 | 0.0399 → 0.0230 | 8.03 → 7.97 |
| ReLU MLP | 89/120 | 0.0410 → 0.0302 | 8.28 → 8.24 |
| RBF SVM | 97/120 | 0.0343 → 0.0245 | 8.00 → 7.91 |

The confidence intervals for the mean query differences included zero. The preliminary evidence is stronger for localization than for query efficiency. It does not establish a query reduction or generalization to natural images.

## Repository status

This README summarizes the pilot results reported in the research proposal. The original experiment notebooks, result files and figures are not yet included in this repository. The figures above are reported results, not independently reproduced runs from this checkout.

Related exploratory geometry experiments: [semantic-manifold-adversarial](https://github.com/PujanAvaiya/semantic-manifold-adversarial).

