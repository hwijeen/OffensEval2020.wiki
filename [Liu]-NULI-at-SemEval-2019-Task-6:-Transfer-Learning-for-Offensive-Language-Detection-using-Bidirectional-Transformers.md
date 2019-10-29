[NULI at SemEval-2019 Task 6: Transfer Learning for Offensive Language Detection using Bidirectional Transformers](https://www.aclweb.org/anthology/S19-2011.pdf)

## Method
* Utilized pre-trained BERT and fine-tuned for 1-2 epochs 
* Logistic Regression, LSTMs were used as baseline models
    * max / average of word vectors using word2vec (google)
    * dictionary Hatebase API 
* Preprocessing steps included the following.
    * emoji substitution
    * hashtag segmentation
    * converting text to lowercase
    * substitute `URL` to `http` (`URL` unavailable in pre-trained embedding / models)
    * consecutive `@user` limited to three times

## Contribution
* Used *pretrained models* effectively and their *preprocessing schemes* are worth trying
* analyzed their weakness on subtask B and C by the following reasons
    1. skewed distribution of classes
    2. small # of training instances

## Limitation
* For subtask B, linear models outperformed BERT.
* Hyperparameters, training details were not  reported in detail.

## Comments
* Code not available, but the model is simply finetuned from the original BERT model. (could be used as our baseline)