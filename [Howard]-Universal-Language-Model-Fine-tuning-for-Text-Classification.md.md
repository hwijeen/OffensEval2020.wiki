[Universal Language Model Fine-tuning for Text Classification](https://arxiv.org/pdf/1801.06146.pdf)

## Goal
  - Effective pretraining and fine tuning techniques for text classification.

## Method
  - General-domain LM pretraining.
  - Target task LM fine tuning, to adapt to idiosyncrasies of target data. Discriminative fine tuning and slanted triangular learning rates are employed in this phase. Lower learning rate for lower layers. 
  - Target task classifier fine tuning. Two additional linear blocks. Concat pooling of last, maxed, averaged. Gradual unfreezing.

## Contribution
  - Propose ULMFiT model that enables robust inductive transfer(CV-like transfer).
  - Propose discriminative fine-tuning slanted triangular learning rates, and gradual unfreezing to avoid catastrophic forgetting during fine tuning.
  - SOTA / sample-efficient / code open

## Limitation
  * Provided vocabulary uses space tokenization.

## Comment
  * The meaning of general domain LM pretraining is concisely written.
  * Specific hyperparameters are provided in the paper.
  * "Max-pooled and mean-pooled representations of he hidden states over as many time steps as fit in GPU memory"

    

