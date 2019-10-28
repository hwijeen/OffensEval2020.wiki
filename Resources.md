## Official links
[Google sites](https://sites.google.com/site/offensevalsharedtask/)  
[Coda Lab]()

## Dataset

[Predicting the Type and Target of Offensive Posts in Social Media (Zampieri et al., 2019)](https://www.aclweb.org/anthology/N19-1144/)

## Useful resources
* [Computational Ethics for NLP](http://demo.clab.cs.cmu.edu/ethical_nlp/)
* [Extended readings](https://docs.google.com/document/d/1vEX-D1naO-lAt99KtR3-2hThE5Tg6ZK1ojE32vAlsYI/edit#)

## Previous work

### SemEval 2019
* Report: [SemEval-2019 Task 6:
Identifying and Categorizing Offensive Language in Social Media
(OffensEval)](https://www.aclweb.org/anthology/S19-2010.pdf)
* Subtask 1 : _1st place_ - [NULI at SemEval-2019 Task 6: Transfer Learning for Offensive Language Detection using Bidirectional Transformers](https://www.aclweb.org/anthology/S19-2011.pdf)
* Subtask 2 : _1st place_ - [jhan014 at SemEval-2019 Task 6: Identifying and Categorizing Offensive
Language in Social Media](https://www.aclweb.org/anthology/S19-2116.pdf)
* Subtask 3 : _2nd place_ - [NLPR@SRPOL at SemEval-2019 Task 6 and Task 5: Linguistically
enhanced deep learning offensive sentence classifier](https://arxiv.org/pdf/1904.05152.pdf)

### Student papers
* [Bidirectional Recurrent Models for Offensive Tweet Classification](https://arxiv.org/pdf/1903.08808.pdf)
* [Combination of multiple Deep Learning architectures for Offensive Language Detection in Tweets](https://arxiv.org/abs/1903.08734)
* [Offensive Language Analysis using Deep Learning Architecture](https://arxiv.org/abs/1903.05280)
* [Absit invidia verbo: Comparing Deep Learning methods for offensive language](https://arxiv.org/abs/1903.05929)
* [An Exploration of State-of-the-art Methods for Offensive Language Detection](https://arxiv.org/abs/1903.07445)
* [Towards NLP with Deep Learning: Convolutional Neural Networks and Recurrent Neural Networks for Offensive Language Identification in Social Media](https://arxiv.org/abs/1903.00665v2)

## Related tasks
* [TRAC shared task - Aggression Identification](https://sites.google.com/view/trac1/shared-task)
    * [Kumar et al., 2018](https://pdfs.semanticscholar.org/a7a6/042e2561f71f8fd46111454940950f3e1028.pdf)
    * 15k Facebook posts & comments
    * English, Hindi
    * Non-aggressive / covertly aggressive / overtly aggressive
* [ALW3: 3rd Workshop on Abusive Language Online](https://sites.google.com/view/alw3/resources?authuser=0)
* Bullying detection
* Hate speech identification
    * [Davidson et al., 2017](https://arxiv.org/pdf/1703.04009.pdf)
        * 24k English tweets
        * non-offensive / hate speech / profanity
* Offensive language
    * [GermEval shared task](https://2019.konvens.org/germeval)
        * offensive language identification in German tweets
        * 8.5k tweets
        * offensive / non-offensive
        * offensive -> profanity / insult / abuse
    * [HASOC 2019](https://hasoc2019.github.io/index.html)
    * [HatEval 2019](https://competitions.codalab.org/competitions/19935)
* [Kaggle - Toxic Comment Classification Challenge](https://www.kaggle.com/c/jigsaw-toxic-comment-classification-challenge)
    * toxic / severe toxic / obscene / threat / insult / identity hate
* [Kaggle - Quora Insincere Questions Classification](https://www.kaggle.com/c/quora-insincere-questions-classification)


------

## External datasets
* Hate Speech Tweets ([Davidson et al., 2017](https://arxiv.org/pdf/1703.04009.pdf))
* Toxicity labels ([Thain et al., 2017](https://figshare.com/articles/Wikipedia_Talk_Labels_Toxicity/4563973))
* TRAC ([Kumar et al., 2018](https://pdfs.semanticscholar.org/a7a6/042e2561f71f8fd46111454940950f3e1028.pdf))
* Offensive dataset([Waseem et al., 2016](https://www.aclweb.org/anthology/N16-2013.pdf))
* Cyberbullying dataset([Chatzakou et al., 2017](https://seclab.bu.edu/people/gianluca/papers/bullying-WEBSCI2017.pdf))

## Sentiment lexicons / sentiment analysis model
* [SocialSent: Domain-Specific Sentiment Lexicons for Computational Social Science](https://nlp.stanford.edu/projects/socialsent/)
* [Kaggle - Sentiment Lexicons for 81 Languages](https://www.kaggle.com/rtatman/sentiment-lexicons-for-81-languages)

## Offensive word lists
* [Offensive/Profane Word List](https://www.cs.cmu.edu/~biglou/resources/)
* [Full List of Bad Words and Top Swear Words Banned by Google](https://www.freewebheaders.com/full-list-of-bad-words-banned-by-google/)

## Pre-trained word embeddings
* FastText
* [GloVe](https://nlp.stanford.edu/projects/glove/)
    * Twitter embeddings from GloVe
* Word2vec

## Preprocessing 
* Normalizing tokens, hashtags, URL, retweets, dates, elongated words, partially hidden words
* Twitter specific tokenizer
    * [Ark Tokenizer](http://www.cs.cmu.edu/~ark/TweetNLP/)
    * [NLTK TweetTokenizer](https://www.nltk.org/api/nltk.tokenize.html)