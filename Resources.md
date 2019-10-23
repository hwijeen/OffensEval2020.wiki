## Official links
[Google sites](https://sites.google.com/site/offensevalsharedtask/)  
[Coda Lab]()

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

## External datasets
* Hate Speech Tweets ([Davidson et al., 2017](https://arxiv.org/pdf/1703.04009.pdf))
* Toxicity labels ([Thain et al., 2017](https://figshare.com/articles/Wikipedia_Talk_Labels_Toxicity/4563973))
* TRAC ([Kumar et al., 2018](https://pdfs.semanticscholar.org/a7a6/042e2561f71f8fd46111454940950f3e1028.pdf))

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