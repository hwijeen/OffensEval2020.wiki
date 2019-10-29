[NLPR@SRPOL at SemEval-2019 Task 6 and Task 5: Linguistically enhanced deep learning offensive sentence classifier](https://arxiv.org/pdf/1904.05152.pdf)

## Goal
- 

## Method
- Features include 1) number of blacklisted words in sentence, 2) number of special characters / uppercase(like Founta), 3) a character language model trained on offensive and not offensive words.
- Ensemble of various models like Transformer with ELMO, random forest, ...
- Preprocessing: substituting user names with \<USER\>, remove link, normalize words and letters, normalize spacing and non-standard characters, over/downsampling of the classes

## Contribution
- Deep learning + statistical models + linguistic features

## Limitation
* Relies on external resources like blacklist, spelling variants, which are not publicly available.
* Features turned out to be detrimental in the task C.

## Comment
* Background section covers literature review to some extent
* [Perplexity from a character based language model](https://arxiv.org/pdf/1809.05157.pdf) is a creative feature.
* [Transformer without tears](https://arxiv.org/abs/1910.05895) introduces a number of tricks to train transformer.

- Down / over sampling is simple elimination and duplication??
* It is reported that random forest works quite well when size of data is limited
* It might be easy to build "White list". Can this be useful?