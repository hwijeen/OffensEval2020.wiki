[Cross-lingual Language Model Pretraining](https://arxiv.org/pdf/1901.07291.pdf)

  ## Goal

  - General purpose sentence representations in cross-lingual context

  ## Method

  - Learn shared BPE with low-resource language (effectively) oversampled.
  - Causal Languae Modeling(CLM) is a auto-regressive LM.
  - Masked Language Model(MLM) extended from pair to consecutive stream
  - **Translation Language Model(TLM)** is to make use of available supervised data
  - CLM, MLM or MLM + TLM. **Alternating** inputs in different language, **alternating** objectives make the model cross lingual.

  ## Contribution

  - New unsupervised method for learning cross-lingual representation
  - New supervised learning objective to improve cross-lingual pretraining
  - SOTA in cross-lingual classification
  - Cross lingual LM imroves low-resource LM

  ## Limitation

  * When using this in monolingual setting, not much novelty in here.

  ## Comment

  * cross-lingual representations can be used to improve the quality of monolingual representations(Faruqui and Dyer, 2014)
  * Aligning sentences for multiple languages 
  * <u>*How do wee finetune with tweet data if sentences are note consecutive?*</u>
  * Do we need cross lingual pretrain? What is the exact objective of the publically available pretrained model?

* Pretraining is even effective in NMT where data is abundant.