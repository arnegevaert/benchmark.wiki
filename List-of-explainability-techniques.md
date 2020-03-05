# Feature Attribution techniques

| Name | Paper | Source | Model requirements | Data type | Remarks | Implemented |
| ---- | ----- | ------ | ------------------ | --------- | ------- | ----------- |
| Gradient | [link](https://arxiv.org/abs/1312.6034) | [Captum](https://captum.ai/api/saliency.html) | Differentiable | Image | None | :heavy_check_mark: |
| InputXGradient | [link](https://arxiv.org/abs/1611.07270) | [Captum](https://captum.ai/api/input_x_gradient.html) | Differentiable | Image | None | :heavy_check_mark: |
| IntegratedGradients | [link](http://arxiv.org/abs/1703.01365) | [Captum](https://captum.ai/api/integrated_gradients.html) | Differentiable | Image | **Needs review** | :heavy_check_mark: |
| DeepLift | [link](https://arxiv.org/abs/1704.02685) | [Captum](https://captum.ai/api/deep_lift.html) | DNN | Image | **Needs review** | :heavy_check_mark: |
| LIME | [link](https://www.kdd.org/kdd2016/papers/files/rfp0573-ribeiroA.pdf) | [Github](https://github.com/marcotcr/lime) | None | Any | None | :x: |
| SHAP | [link](https://arxiv.org/abs/1705.07874) | [Github](https://github.com/slundberg/shap) | None | Any | None | :x: |



# Rule-based techniques
**NOTE: ** these papers have not been verified, might not perfectly fit the definition
- Anchors (https://www.aaai.org/ocs/index.php/AAAI/AAAI18/paper/view/16982)
- Sufficient Input Subsets (http://arxiv.org/abs/1810.03805)
- MES (https://ieeexplore.ieee.org/document/7738872)
- MARLENA (https://link.springer.com/chapter/10.1007/978-3-030-24409-5_9)
- BETA (http://arxiv.org/abs/1707.01154)
- LORE (http://arxiv.org/abs/1805.10820)
- CEM/PP (http://arxiv.org/abs/1802.07623)

# Counterfactual explanations
**NOTE: ** these papers have not been verified, might not perfectly fit the definition
- Wachter et al. (http://arxiv.org/abs/1711.00399)
- CERTIFAI (http://arxiv.org/abs/1905.07857)
- CEM/PN (http://arxiv.org/abs/1802.07623)
- Van Looveren et al. (http://arxiv.org/abs/1907.02584)
- McGrath et al. (http://arxiv.org/abs/1811.05245)
- Growing Spheres (http://arxiv.org/abs/1712.08443)

