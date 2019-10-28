[One-step and Two-step Classification for Abusive Language Detection on Twitter, 2017](https://arxiv.org/abs/1706.01206)

## Goal
- Compare 1 step multi-class classification and 2 step apporach(abusive and then type) in abusive language detection

## Method
- CharCNN / WordCNN / HybridCNN
- 1 step / 2 step

## Contribution
- Compare two apporaches and found out that 2 step approach performs better
- Use CNN model

## Limitation
* Not much novelty

## Comment
* They segmented hastags into smaller units using a library by [Segaran and Hammerbacher](). Subword segmentation of hastags will help.
* Should we make subtask-B and C more fine grained?