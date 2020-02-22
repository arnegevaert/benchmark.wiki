This is the wiki for the ML explainability benchmark.
We make a distinction between 3 types of explainability techniques, each with their own set of metrics:
- Feature Attribution techniques: techniques that, given an input sample and a model, return an importance score for each input feature.
- Rule-based techniques: techniques that, given an input sample and a model, return a subset of the inputs that sufficiently cause the prediction.
- Counterfactual explanations: techniques that, given an input sample and a model, return a new sample in which a minimal amount of changes are made to flip the prediction.

Some metrics can be shared among types of explanations (e.g. scalability w.r.t. input dimensionality)

## Notes
- The category of Feature Attribution techniques might have to be split according to type of input domain: image/tabular (some techniques only work on tabular data)