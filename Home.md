Welcome to the diffusion wiki!
1. Background of the mission:  
   how to use guided diffusion: first divide the input data into several parts according to their location, and then proceeed diffusion method using every 2 ajacent parts, one part can serve as the guidance in diffusion. The outputs will have overlap, the result's quality can be evaluated by the similarity between the overlaps.


2. Papers:
[CLASSIFIER-FREE DIFFUSION GUIDANCE.pdf](https://github.com/ingenieur-zhang/diffusion/files/10339528/CLASSIFIER-FREE.DIFFUSION.GUIDANCE.pdf)
classifier free guidance:
with classifier:

[Kim_DiffusionCLIP_Text-Guided_Diffusion_Models_for_Robust_Image_Manipulation_CVPR_2022_paper.pdf](https://github.com/ingenieur-zhang/diffusion/files/10340365/Kim_DiffusionCLIP_Text-Guided_Diffusion_Models_for_Robust_Image_Manipulation_CVPR_2022_paper.pdf)
use clip to replace log gradient for f(x).g(x)
use  Directional CLIP similarity (Sdir), segmentation-consistency (SC), and face identity similarity (ID) as evaluation metrics

[csdi-conditional-score-based-diffusion-models-for-probabilistic-time-series-imputation-Paper.pdf](https://github.com/ingenieur-zhang/diffusion/files/10340371/csdi-conditional-score-based-diffusion-models-for-probabilistic-time-series-imputation-Paper.pdf)
similiar to our mission, sample gaussian noise in the process of reverse diffusion to "fill the holes" in time serial signal.

[GLIDE Towards Photorealistic Image Generation and Editing with.pdf](https://github.com/ingenieur-zhang/diffusion/files/10340374/GLIDE.Towards.Photorealistic.Image.Generation.and.Editing.with.pdf)
