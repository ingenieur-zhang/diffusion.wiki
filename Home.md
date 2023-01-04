Welcome to the diffusion wiki!
1. Background of the mission:  
   how to use guided diffusion: first divide the input data into several parts according to their location, and then proceeed diffusion method using every 2 ajacent parts, one part can serve as the guidance in diffusion. The outputs will have overlap, the result's quality can be evaluated by the similarity between the overlaps.


2. Papers:
[CLASSIFIER-FREE DIFFUSION GUIDANCE.pdf](https://github.com/ingenieur-zhang/diffusion/files/10339528/CLASSIFIER-FREE.DIFFUSION.GUIDANCE.pdf)
classifier free guidance:
with classifier:

[Kim_DiffusionCLIP_Text-Guided_Diffusion_Models_for_Robust_Image_Manipulation_CVPR_2022_paper.pdf](https://github.com/ingenieur-zhang/diffusion/files/10340365/Kim_DiffusionCLIP_Text-Guided_Diffusion_Models_for_Robust_Image_Manipulation_CVPR_2022_paper.pdf)
use clip to replace log gradient rxt log pφ(yjxt)for f(x).g(x)
use  Directional CLIP similarity (Sdir), segmentation-consistency (SC), and face identity similarity (ID) as evaluation metrics

[csdi-conditional-score-based-diffusion-models-for-probabilistic-time-series-imputation-Paper.pdf](https://github.com/ingenieur-zhang/diffusion/files/10340371/csdi-conditional-score-based-diffusion-models-for-probabilistic-time-series-imputation-Paper.pdf)
similiar to our mission, sample gaussian noise in the process of reverse diffusion to "fill the holes" in time serial signal.
<img width="656" alt="csdi" src="https://user-images.githubusercontent.com/44316095/210668166-f2b2d7c2-e654-49c9-9ea6-afb22a3bb0d6.png">


[GLIDE Towards Photorealistic Image Generation and Editing with.pdf](https://github.com/ingenieur-zhang/diffusion/files/10340374/GLIDE.Towards.Photorealistic.Image.Generation.and.Editing.with.pdf)
