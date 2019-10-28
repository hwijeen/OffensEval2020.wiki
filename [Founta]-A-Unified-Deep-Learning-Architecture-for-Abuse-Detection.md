[A Unified Deep Learning Architecture for Abuse Detection, 2018](https://arxiv.org/pdf/1802.00385.pdf#page=10&zoom=100,0,532)
# Goal

- Detect an abusive language using text and meta data.

## Method

- Text processing model(RNN) and **metadata processing model**(batch norm + MLP). Final representations are concatenated to make a final prediction with softmax layer.

- **Train two networks alternatively**. Only one network is updated at a time with a given input. Alternative apporoaches include transfer learning and transfer learning with fine tuning. 

## Contribution

- Combining all available metadata for detecting abusive behavior
- Training technique that focuses separately on each input by alternating training between them.
- Adaptation to different domains without further tuning(cyberbullying, offensive, hate, sarcasm).

## Limitation

* Among different types of metadata, tweet based one would be the only one available in our task. This includes number of hasgtags, mentions, upper case words, URLs, etc.

## Comment

* Extracting feature and building a separate network for it seems to help.

* How is this task different from classical spam filtering?

* A version of [Glove](https://nlp.stanford.edu/projects/glove/) is trained on twitter data.





