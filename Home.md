Welcome to the diffusion wiki!

## 1. our mission
**Background of the mission**:  
   
**how to recognize features:**
use a feature extractor, if we let the features go through diffusion, could this be more effective than raw image?

**how to use conditional guidance**: 
use classifier free guidance like in GLIDE, how to design a text encoder for sensor's data? GlIDE uses an encoding transformer.
we can use both words and image as input, only generate the interested parts in the image 
  


**how to evaluate:**
 
  
**how to train:** 
One problem is we don't know the ground truth missing value in practise. in [csdi-conditional-score-based-diffusion-models-for-probabilistic-time-series-imputation-Paper.pdf](https://github.com/ingenieur-zhang/diffusion/files/10340371/csdi-conditional-score-based-diffusion-models-for-probabilistic-time-series-imputation-Paper.pdf) gives a self-supervised leaning procedure. 
<img width="749" alt="csdi_train" src="https://user-images.githubusercontent.com/44316095/210675167-7f91a745-f076-45ef-8096-ba05207903b5.png">

 

## 2.conditional guidance

[https://github.com/openai/guided-diffusion](https://github.com/openai/guided-diffusion)
this is a repo of sampling with classifier guidance.

condition function: 


<img width="494" alt="conditionfunction" src="https://user-images.githubusercontent.com/44316095/217701398-d84b25cc-c6eb-402e-8ed2-61e1cb1e3654.png">
: 



<img width="548" alt="conditionalgo" src="https://user-images.githubusercontent.com/44316095/217701759-b0ea751a-8afd-4a7d-9ec2-b041c41abd9c.png">


with text guidance:

classifier free guidance has better result in GLIDE, see the code.


<img width="422" alt="198db092fbe6c75668c9dc441fb7421" src="https://user-images.githubusercontent.com/44316095/217849671-f8b13938-63c8-4e3e-8704-5ad47e15a3f1.png">


<img width="423" alt="7a26c0819ac24859ae26ab4c38465bb" src="https://user-images.githubusercontent.com/44316095/217849666-9584aca1-7b14-4f79-bdc7-8bcf847a3dc1.png">




## 3. Papers
[CLASSIFIER-FREE DIFFUSION GUIDANCE.pdf](https://github.com/ingenieur-zhang/diffusion/files/10339528/CLASSIFIER-FREE.DIFFUSION.GUIDANCE.pdf)

classifier free guidance: Classifier-free guidance has two appealing properties. First, it allows a single model to leverage its own knowledge during guidance, rather than relying on the knowledge of a separate (and sometimes smaller) classification model. Second, it simplifies guidance when conditioning on information that is difficult to predict with a classifier (such as text)

with classifier: i think in our mission it make sense to use a classifier, the label of class could be direction of the curve. 



[Kim_DiffusionCLIP_Text-Guided_Diffusion_Models_for_Robust_Image_Manipulation_CVPR_2022_paper.pdf](https://github.com/ingenieur-zhang/diffusion/files/10340365/Kim_DiffusionCLIP_Text-Guided_Diffusion_Models_for_Robust_Image_Manipulation_CVPR_2022_paper.pdf)

use clip to replace log gradient ▽log p(y|x) with f(x).g(x)

use  Directional CLIP similarity (Sdir), segmentation-consistency (SC), and face identity similarity (ID) as evaluation metrics



[csdi-conditional-score-based-diffusion-models-for-probabilistic-time-series-imputation-Paper.pdf](https://github.com/ingenieur-zhang/diffusion/files/10340371/csdi-conditional-score-based-diffusion-models-for-probabilistic-time-series-imputation-Paper.pdf)

similiar to our mission, sample gaussian noise in the process of reverse diffusion to "fill the holes" in time serial signal. we can change that to space signal.

<img width="656" alt="csdi" src="https://user-images.githubusercontent.com/44316095/210668166-f2b2d7c2-e654-49c9-9ea6-afb22a3bb0d6.png">



[NeurIPS-2021-structured-denoising-diffusion-models-in-discrete-state-spaces-Paper.pdf](https://github.com/ingenieur-zhang/diffusion/files/10352488/NeurIPS-2021-structured-denoising-diffusion-models-in-discrete-state-spaces-Paper.pdf)
D3PM accommodates discrete data in diffusion models by constructing the forward noising process with absorbing state kernels or discretized Gaussian kernels




[Gu_Vector_Quantized_Diffusion_Model_for_Text-to-Image_Synthesis_CVPR_2022_paper.pdf](https://github.com/ingenieur-zhang/diffusion/files/10348464/Gu_Vector_Quantized_Diffusion_Model_for_Text-to-Image_Synthesis_CVPR_2022_paper.pdf)




[GLIDE Towards Photorealistic Image Generation and Editing with.pdf](https://github.com/ingenieur-zhang/diffusion/files/10340374/GLIDE.Towards.Photorealistic.Image.Generation.and.Editing.with.pdf)




[diffusion models_ a comprehensive survey of methods and applications.pdf](https://github.com/ingenieur-zhang/diffusion/files/10348420/diffusion.models_.a.comprehensive.survey.of.methods.and.applications.pdf)



