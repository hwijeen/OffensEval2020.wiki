* [Mean Birds: Detecting Aggression and Bullying on Twitter (2017)](https://arxiv.org/pdf/1702.06877.pdf)

## Goal
Detecting cyberaggression and cyberbullying on twitter

## Method
* 1.6M tweets (1M normal, 650K hate related)
* extract user / text / network based features
* Random Forest classifier to distinguish bully / aggressive / spam / normal accounts (0.907 AUC)

## Contributions
* leveraged various insights in distinguishing different kinds of user behavior
* used network-based features effectively, which haven’t been dealt extensively in previous work

## Limitations
* the model is limited to user classification which is not as fine-grained as detecting the tweet itself, and requires additional information.

## Comments
* Their datasets are available upon request.
* Hatebase database - crowdsourced list of hate words (score on a [0, 100] scale)
* List of swear words
* Converted text to lowercase, but used uppercase text as a feature, in case it's indicative of 'shouting'
* Check if we have other data besides text