## Your classifier is secretly an energy based model and you should treat it like one.

W. Grathwohl, D. Duvenaud, K. Wang, J. Jacobsen, K. Swersky, and M. Norouzi. (2020). Your classifier is secretly an energy based model and you should treat it like one. arXiv:1912.03263v3

This is the paper that is most closely related to what we are doing. This paper explains the need to find the data's PDF and attempts to do so by sampling the equation that expresses the PDF. They use Stochastic Gradient Langevin Dynamics (SGLD) to do so. (While we reduce the variance in energy).

Our goal is match the results for this paper in terms of calibration, accuracy, and robustness while improving in terms of speed and stability.

##  Loss Functions for Discriminative Training of Energy-Based Models. 

Yann LeCun and Fu Jie Huang. 2005. Loss Functions for Discriminative Training of Energy-Based Models. 

http://proceedings.mlr.press/r5/lecun05a/lecun05a.pdf

An early paper claiming to be the first to describe what makes for a good Loss Function for an EBM. 

Specifically, it lists 6 conditions for the energy and loss function for EBM classification that must be met. It then gives examples of then-current loss functions that meet those conditions and examines popular loss functions that do not met these conditions. One thing that is made clear is this: many viable and popular (at the time) loss functions do not meet all 6 conditions.

It does not appear that any of these loss functions discussed here match the one we use.

Further reading: This paper specifically warns against loss functions that make the energy constant for all inputs/outputs and refers to this as the "collapse problem."

## A tutorial on energy-based learning.

Yann LeCun, Sumit Chopra, Raia Hadsell, M Ranzato, and F Huang. A tutorial on energy-based learning. Predicting structured data, 1(0), 2006.

The second section is specifically on loss functions. It is neat to see that at this point the SotA was focused still on finding the normalization constant. It is important to note also that the SotA was focused on the average energy of the model and not the variance of the energy of the model.

This paper also lists all the popular (at the time) loss functions and none do what we do.

## On learning non-convergent short-run mcmc toward energy-based model.

Erik Nijkamp, Song-Chun Zhu, and Ying Nian Wu. On learning non-convergent short-run mcmc toward energy-based model. arXiv preprint arXiv:1904.09770, 2019b.

Closely related paper. It tries to do what the SGLD paper does but with MCMC sampling.

## On the anatomy of mcmc-based maximum likelihood learning of energy-based models.

Erik Nijkamp, Mitch Hill, Tian Han, Song-Chun Zhu, and Ying Nian Wu. On the anatomy of mcmc-based maximum likelihood learning of energy-based models. arXiv preprint arXiv:1903.12370, 2019a.

Another MCMC-based approach.

## Implicit generation and generalization in energy-based models.

Yilun Du and Igor Mordatch. Implicit generation and generalization in energy-based models. arXiv preprint arXiv:1903.08689, 2019.

Uses a mix of SGLD and MCMC to sample the equation.

Note: this paper has a very good summary of EBM and connects them to GAN. Also has good robustness results to think about/compare to.

## A theory of generative convnet.

Jianwen Xie, Yang Lu, Song-Chun Zhu, and Yingnian Wu. A theory of generative convnet. In
International Conference on Machine Learning, pp. 2635–2644, 2016

Another Langevin dynamics approach.

## Conditional random fields: Probabilistic models for segmenting and labeling sequence data.

John Lafferty, Andrew McCallum, and Fernando Pereira. Conditional random fields: Probabilistic models for segmenting and labeling sequence data. In Proc. International Conference on Machine Learning (ICML), 2001.

This paper talks about Maximum Entropy Markov Models (MEMM) and conditional random feilds (CRF). This is an early attempt to combine EBM with MM. I found this paper from the 2005 LeCun paper and it looked similar to what we do but was ultimately different.