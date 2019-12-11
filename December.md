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
1. Ablation study
2. Finetune BERT language model w/ twitter corpus
3. Add dataset for task A

## TODO
* confirm registration