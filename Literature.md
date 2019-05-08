# Table of Content

1. [Deep Learning of Representations: Looking Forward, 2013](https://github.com/Mr-Pepe/dl4cv/wiki/Literature#deep-learning-of-representations-looking-forward)
1. [beta-VAE: Learning Basic Visual Concepts with a Constrained Variational Framework, 2017](https://github.com/Mr-Pepe/dl4cv/wiki/Literature#beta-vae-learning-basic-visual-concepts-with-a-constrained-variational-framework)
1. [Isolating sources of disentanglement in variational autoencoders, 2018](https://github.com/Mr-Pepe/dl4cv/wiki/Literature#isolating-sources-of-disentanglement-in-variational-autoencoders)
1. [Discovering physical concepts with neural networks, Sep 2018](https://github.com/Mr-Pepe/dl4cv/wiki/Literature#discovering-physical-concepts-with-neural-networks)
1. [Learning Interpretable Disentangled Representations using Adversarial VAEs, Apr 2019](https://github.com/Mr-Pepe/dl4cv/wiki/Literature#learning-interpretable-disentangled-representations-using-adversarial-vaes)


## [Deep Learning of Representations: Looking Forward](https://arxiv.org/pdf/1305.0445)
See Chapter 6: Disentangling

## [beta-VAE: Learning Basic Visual Concepts with a Constrained Variational Framework](https://openreview.net/pdf?id=Sy2fzU9gl)

We propose β-VAE, a deep unsupervised generative approach for disentangled factor learning that can automatically discover the independent latent factors of variation in unsupervised data. Our approach is based on the variational autoencoder (VAE) framework.

With β > 1 the model is pushed to learn a more efficient latent representation
of the data, which is disentangled if the data contains at least some underlying factors of variation
that are independent.

Finally, to help quantify the differences, we develop a new measure of disentanglement.



## [Isolating sources of disentanglement in variational autoencoders](https://arxiv.org/pdf/1802.04942)
We decompose the evidence lower bound to show the existence of a term measuring the total correlation between latent variables. We use this to motivate our β-TCVAE (Total Correlation Variational Autoencoder), a refinement of the state-of-the-art β-VAE objective for learning disentangled representations, requiring no additional hyperparameters during training.

 Unsupervised learning of disentangled representations is inherently
a difficult problem due to the lack of a prior for semantic awareness, but we show some evidence
in simple datasets with uniform factors that independence between latent variables can be strongly
related to disentanglement.



## [Discovering physical concepts with neural networks](https://arxiv.org/pdf/1807.10300)

Learning physical formulas.
Latent variables will be the minimal variable set to solve the problem (e.g. spring constant and damping factor for 1D pendulum)
  - Use disentanglement strategies!

Uses well defined input and output of the problem to learn:
2. explicitly (readable from latent space) the necessary variables
2. implicitly (encoded in the network) the physical functions
in a supervised manner

## [Learning Interpretable Disentangled Representations using Adversarial VAEs](https://arxiv.org/pdf/1904.08491)
 In this work, we propose a framework for learning disentangled representations in medical imaging in an unsupervised manner. To our knowledge, this is the first work that analyzes the strength of unsupervised disentan-
gled feature representations in medical imaging and proposes a framework that is well suited to medical applications. We propose a novel residual adversarial VAE with total correlation constraint This enhances the fidelity of the reconstruction and captures more details that describe better the underlying generative factors.