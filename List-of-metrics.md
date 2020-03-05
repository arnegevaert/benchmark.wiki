# Feature Attribution specific
## Accuracy
Given (partial) ground truth about feature importances, FA method should match this ground truth as well as possible. This can be measured in several ways:
### Using adversarial examples:
  - Generate (localized https://arxiv.org/abs/1801.02608) adversarial noise to change the output of the model
  - Calculate feature attribution on adversarial example
  - Feature attribution should correlate with adversarial noise
### Using synthetic data:
  - Generate dataset where parts of input cause the output label, other parts are noise
  - Feature attribution should match these parts
### Using model masking:
  - Create a model on an existing dataset that only looks at part of the input
  - Train it to predict a property that depends on ALL the remaining features (e.g. Y=1 iff ALL remaining features > 0.5)
  - Attribution should match exactly with the unmasked parts of the input, as the method by definition doesn't look at the masked parts, and needs ALL of the unmasked parts to accurately predict.

## Sensitivity/input invariance
Noise/constant shifts in input that don't change the model output should not change the attribution.
- Add uniform noise to image and measure change in attribution :heavy_check_mark: 
- Add constant mean shift to image and measure change in attribution :heavy_check_mark: 

## Relevance
Features that are deemed important should have a large influence on the model output.
This can be quantified in multiple ways:
- Mask important features and measure output confidence decrease :heavy_check_mark: 
- Overlay important features on random background and measure confidence increase

## Dependence on model parameters
See also: Sanity Checks for Saliency Maps (https://arxiv.org/abs/1810.03292)

## Dependence on labels
See also: Sanity Checks for Saliency Maps (https://arxiv.org/abs/1810.03292)

# Rule-based specific

# Counterfactual specific

# Shared
## Stability (all)
W.r.t. hyperparameters: output should change as little as possible if hyperparameters are varied

## Scalability (all)
- [ ] w.r.t. input dimensionality: measure execution time per sample for varying dimensionality
- [ ] w.r.t. amount of explanations: measure execution time per sample for varying total amount of samples (some methods require training a model once that can be re-used for multiple explanations)