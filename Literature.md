# Table of Content

1. [beta-VAE: Learning Basic Visual Concepts with a Constrained Variational Framework, 2017](https://github.com/Mr-Pepe/dl4cv/wiki/Literature#beta-vae-learning-basic-visual-concepts-with-a-constrained-variational-framework)
1. [Discovering physical concepts with neural networks, Sep 2018](https://github.com/Mr-Pepe/dl4cv/wiki/Literature#discovering-physical-concepts-with-neural-networks)
1. [Learning Interpretable Disentangled Representations using Adversarial VAEs, Apr 2019](https://github.com/Mr-Pepe/dl4cv/wiki/Literature#learning-interpretable-disentangled-representations-using-adversarial-vaes)

## [Discovering physical concepts with neural networks](https://arxiv.org/pdf/1807.10300)

Learning physical formulas.
Latent variables will be the minimal variable set to solve the problem (e.g. spring constant and damping factor for 1D pendulum)
  - Use disentanglement strategies!

Uses well defined input and output of the problem to learn:
2. explicitly (readable from latent space) the necessary variables
2. implicitly (encoded in the network) the physical functions
in a supervised manner

## [beta-VAE: Learning Basic Visual Concepts with a Constrained Variational Framework](https://openreview.net/pdf?id=Sy2fzU9gl)

We propose β-VAE, a deep unsupervised generative approach for disentangled factor learning that can automatically discover the independent latent factors of variation in unsupervised data. Our approach is based on the variational autoencoder (VAE) framework.

With β > 1 the model is pushed to learn a more efficient latent representation
of the data, which is disentangled if the data contains at least some underlying factors of variation
that are independent.

Finally, to help quantify the differences, we develop a new measure of disentanglement.

## [Learning Interpretable Disentangled Representations using Adversarial VAEs](https://arxiv.org/pdf/1904.08491)