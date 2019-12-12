# 12/9
## DONE
* Experiments
    * preprocessing ablation study
    * effect of data size
* Ideas on how to integrate linguistic features
    1. Lexical cues of epistemological bias
        * insert a token that specifies the type of verb (e.g. assertive) in front of the token
    2. Offensive word list
        * word counts as tokens (separate embedding)
            * concatenate as tokens at the end of sentence (e.g. [101, 320, 25, 431] + [1, 1] for [sexism, racism])
            * concatenate the embedding to sentence embedding
            
## TODO
* confirm registration
* analyze experimental results

# 12/10
## DONE
### Error Analysis
#### Observations
1. The appearance of a *certain word* tends to determine the final decision.
    * e.g. one offensive word -> OFF, no offensive word -> NOT
    * How can we prevent the model from relying on these words and enforce it to attend to larger context?
    * -> *Let's try masking the offensive words.*
2. `<has_cap>`, `<all_cap>` seems to wash out important information in sentences when they appear to frequently.
    * -> *Compare*
### Ablation study
1. Preprocessing
2. Size
2. Finetune BERT language model w/ twitter corpus
3. Add dataset for task A

## TODO
* ~~confirm registration~~

### Model
1. Switch model
    1. XLM
    2. BERT big
    3. ROBERTA
2. Try using BERT's other layers
3. LM finetuning w/ twitter data
4. If 3. works well -> Train BERT / XLM *from scratch* using twitter + reddit corpus (OpenWebText)

### Preprocessing
* Masking out offensive words
    * Only @ training time
    * How do the errors change? FP / FN rate?
    * Changing mask ratio from beginning to end of training

### Linguistic & Lexical cues
* How should we leverage these features wisely in addition to contextual embeddings?

### Etc
* Is there a better way to combine word embeddings instead of a simple average?
* Results of BERT quite unstable 🙁 -> use cross-validation at final model selection