# 10/22
## Problems to tackle
1. Imbalance
    - Use external data (Offensive or not classification)
2. Small data size
    - External data?
3. Language of social media
    - Normalize with preprocessing

## Ideas
- Using NE information in sub-task C
- Data augmentation using offensive word list?

## TODO
### Jimin
- How to deal with imbalance data in anomaly detection?
- Oversampling in deep learning?
- Weights on loss function

### Hwijeen
- How is "no answer" dealt in QA?
- Kaggle Quora toxic classification kernel
- Look at data

## Questions
- Present our roadmap
- Tips regarding three main concerns

# 10/23
## 1. Related Work
Summarize papers **briefly** by their _goal, method, contributions, limitations_
* [A Unified Deep Learning Architecture for Abuse Detection](https://arxiv.org/abs/1802.00385)
* [Mean Birds: Detecting Aggression and Bullying on Twitter](https://arxiv.org/abs/1702.06877)

## 2. Baseline
* [OffensEval 2019 baseline papers](https://github.com/hwijeen/OffensEval2020/wiki/Resources#previous-work)
    * Check if code is available
* [huggingface/transformers](https://github.com/huggingface/transformers)

## Etc
* external sources (data / library / preprocessing tips)
* look up papers on microaggression
    * *Finding Microaggressions in the Wild: A Case for Locating Elusive Phenomena in Social Media Posts (EMNLP 2019)*
* prev baseline error analysis
    * mentioned in paper
    * not mentioned but discovered from actual implementation
    * valuable resource for brainstorming new ideas!

# 10/30

* Random forest - captures `OTHER` case well
* Subtask B, C - Random forest + deep learning features + *idea using domain knowledge / external resources* might boost performance!
* learn BERT interface!
    * requires BERT tokenizer :( (<-> ELMo, but our prob is sentence classification, so let's just use BERT!)
    * BERT is pretrained w/ google book corpus. discrepency w/ our data. Is there BERT / XLnet trained w/ noisy data?
    * build pipeline w/o finetuning
    * add finetuning
* Preprocessing
    * gather all possible methods and their effect on performance
    * why would this be effective? 
* Additional lexicon / resources
    * Which features would they capture that's been ignored by BERT?
    * [Mind Your POV: Convergence of Articles and Editors Towards Wikipedia’s Neutrality Norm](https://arxiv.org/pdf/1809.06951.pdf)
* Brainstorming - data augmentation?
    * *noisy* data augmentation (tricky)
    * leverage unlabeled twitter data
        * extract (obviously) offensive data using lexicons
* Implementation
    * importing different lexicons in a standardized way ... etc
    * modularize preprocessing for easier ablation study

## TODO (~ 11/6)

### Read
* [Mind Your POV: Convergence of Articles and Editors Towards Wikipedia’s Neutrality Norm](https://arxiv.org/pdf/1809.06951.pdf)

### Hwijeen
* torchtext
* preprocessing methods

### Jimin
* BERT huggingface