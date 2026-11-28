# Generative Class Geometry and Classifier Boundary Prediction

Can the geometry of independently fitted class distributions tell us where an unknown classifier places its decision boundary before we query it?

This project investigates a decision-only setting in which the classifier returns predicted labels. The initial study uses synthetic two-moons data and independently fitted class Gaussian mixture densities. The class contrast provides a candidate crossing direction and a local approximation to the class ambiguity surface. Label queries verify proposed crossings.

## Notebooks

| Notebook | Experiment |
| --- | --- |
| [Synthetic hard-label boundary prediction](notebooks/Synthetic_Hard_Label_Boundary_Prediction.ipynb) | Initial 35-point feasibility study with one MLP classifier |
| [Synthetic anchor boundary experiment](notebooks/Professor_Synthetic_Anchor_Boundary_Experiment.ipynb) | Main 120-point study with three classifier families, exact and cached Hessians, and fixed-ray diagnostics |

Both notebooks contain the original executed outputs.

## Mathematical idea

In the synthetic experiments, let h(x) = log p₁(x) − log p₀(x), the contrast between normalized class-conditional GMM log densities under equal class priors. The larger study uses eight mixture components per class, with no neural energy model or additional fitted intercept. Along a fixed direction v, the first-order approximation is h(x) + t ∇h(x)ᵀv. The second-order approximation adds (t²/2) vᵀ∇²h(x)v. Solving the respective local equations provides candidate crossing distances, which can be checked using predicted labels.

The larger synthetic experiment also tests Hessian reuse at representative anchors, using geometry-validation data to set audit thresholds. Whether these results extend to independently learned neural energy models and natural images remains an open question.

## Preliminary two-moons results

The larger notebook records an experiment on 120 shared, correctly classified source points, comparing first-order and exact second-order predictions for three independently trained classifier families. The query budget was 28 per image.

| Classifier | Closer verified crossing with second order | Median radial error, first → second order | Mean queries, first → second order |
| --- | ---: | ---: | ---: |
| Tanh MLP | 89/120 | 0.0399 → 0.0230 | 8.03 → 7.97 |
| ReLU MLP | 89/120 | 0.0410 → 0.0302 | 8.28 → 8.24 |
| RBF SVM | 97/120 | 0.0343 → 0.0245 | 8.00 → 7.91 |

Verified crossing distances refer to the returned target-side endpoints, not the global nearest decision boundary. Fixed-ray errors use separate diagnostic queries. The confidence intervals for the mean query differences included zero. The preliminary evidence is stronger for localization than for query efficiency. It does not establish a query reduction or generalization to natural images.

## Repository status

The original executed notebooks are included, along with their saved outputs. Open the notebooks in Jupyter or Colab using Python, NumPy, SciPy, pandas, scikit-learn and Matplotlib. They generate the synthetic data, fit the models and export results. Standalone result archives and figures have not been uploaded separately. The results above were checked against the saved notebook outputs; no new runs are claimed.

Related exploratory geometry experiments: [semantic-manifold-adversarial](https://github.com/PujanAvaiya/semantic-manifold-adversarial).

