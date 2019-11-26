# 11/11

## Jimin
* Testing BertForSequenceClassification
    * [Source code for transformers](https://huggingface.co/transformers/_modules/transformers/modeling_bert.html)
    * [BERT Word Embeddings Tutorial](https://mccormickml.com/2019/05/14/BERT-word-embeddings-tutorial/)
    * [ThilinaRajapakse - BERT_binary_text_classification/BERT.ipynb](https://github.com/ThilinaRajapakse/BERT_binary_text_classification/blob/master/BERT.ipynb)
    * [BERTology](https://huggingface.co/transformers/bertology.html)
    * error message
        * `RuntimeError: cublas runtime error : library not initialized at /opt/conda/conda-bld/pytorch_1570910687230/work/aten/src/THC/THCGeneral.cpp:216`
* TODO
    * tutorial with toy dataset
    * ~different ways to finetune~
    * ~difference with its variants~
    * debug
    * integrate with data feeder from Hwijeen

## Hwijeen
* Building data loading pipeline
* TODO
    * Convert target variable from string to float
    * logging
    * Deal with test data (without label)
    * Preprocessing function builder using [functools.reduce](https://mathieularose.com/function-composition-in-python/)

----

# 11/13

## Data Loading + Preprocessing (Hwijeen)
### Torchtext
* Field - holds configuration for each *column*
    * `numericalize` - uses Vocab for string to integer
    * Overriden in our case (w/ BERT tokenizer)
* Example - actual data. row-wise.
* Dataset
    * Preprocessing according to the corresponding scheme of field
    * Tokenizing to list of strings
* **DataIterator**
    * BucketIterator
    * String to integer
    * Efficient use of memory
* *Vocab*
    * Won't be using it thanks to BERT
    * One Vocab per Field
    * `field.build_vocab()`

### Preprocessing
* pipelining? - Spacy, torchtext
* functools, reduce
* **specific techniques**
    * augment BERT vocab
    * sentence splitting
* **EDA**
    * ratio of `UNK`
* Without BERT? (later)

## Using BERT (Jimin)
### Finetuning
* When BERT is finetuned, *all layers* are trained, for a *few* epochs
* It is very easy to overfit if you fine-tune the whole model for a long time on a small amount of data.
* Common practice
    1. Try evaluation w/o any training
    2. Try evaluation after 1 epoch
    3. Try for more epochs.
* [**Universal Language Model Fine-tuning for Text Classification**](https://arxiv.org/pdf/1801.06146.pdf)

### `BertModel` and its variants

1. `BertModel`

* **Inputs**
    * input_ids : `torch.LongTensor` of shape `(batch_size, seq_length)`
    * inputs_embeds (*optional*) : `torch.FloatTensor` of shape `(batch_size, sequence_length, embedding_dim)` (if you don't want to use the pretrained embedding lookup matrix)
* **Outputs**
    * tuple of (last_hidden_state, pooler_output) *+ (hidden_states, attentions)*
    * last_hidden_state : `(batch_size, sequence_length, hidden_size)`
    * pooler_output : `(batch_size, hidden_size)`
        * Last layer hidden-state of the first token of the sequence (classification token) further processed by a Linear layer and a Tanh activation function. 
        * The Linear layer weights are trained from the next sentence prediction (classification) objective during Bert pretraining. 
        * This output is usually not a good summary of the semantic content of the input, you’re **often better with averaging or pooling the sequence of hidden-states** for the whole input sequence.

2. `BertForSequenceClassification`
> Bert Model transformer with a sequence classification/regression head on top (a linear layer on top of the pooled output) e.g. for GLUE tasks.

* `num_labels` can be specified when initialized

* **Inputs**
    * same as `BertModel`
    * labels (*optional*) : `torch.LongTensor` of shape `(batch_size,)`
        * Labels for computing sequence classification loss
        * if 2 categories -> 0 / 1
        * If `config.num_labels == 1` a regression loss is computed (Mean-Square loss)
        * If `config.num_labels > 1` a classification loss is computed (Cross-Entropy).
* **Outputs**
    * loss (*optional*) : returned if `labels` is provided. `torch.FloatTensor` of shape `(1,)`
    * logits : `torch.FloatTensor` of shape `(batch_size, config.num_labels)`

### So what's *our* fine-tuning scheme?
* *Option 1*
    * use `BertModel`'s `last_hidden_state` -> **pooling** -> output layer
    * pooling can be an additional linear layer / simple average
    * random initialization on *pooling layer and output layer*
* *Option 2*
    * use `BertModel`'s `pooler_output` -> output layer
    * random initialization on *output layer*
    * using initial weights trained from next sentence prediction task

## TODO

### Jimin
* make `model.py`
* read ULMfit

### Hwijeen
* make `trainer.py`

### Both
* dataloader + model + trainer -> run entire process!
* EDA
    * which preprocessing methods should we use?

----

# 11/17

## Handling emojis

* 3626 emojis in our dataset (390 unique emojis)
* Skewed distribution
    * 160 emojis appear *once*
    * 272 emojis appear less than 5 times
    * *High-frequency emojis are usually more informative in terms of sentiment*
        * e.g. top 6 emojis: 😂-546, 🇺🇸-378, 🤣-213, ❤︎-167, 😭-102, 😍-83

* Considered `[UNK]` w/ BERT tokenizer
* Possible options
    1. Remove
    2. Demojize w/ `emoji` library (e.g. 👍 -> `:thumbs_up:`? `thumbs up`?)
        * `:face_with_tears_of_joy:`, `:rolling_on_the_floor_laughing:` -> what if we extract verbs / informative words using a sentiment lexicon?
    3. Add emojis to BERT vocab

## BertTokenizer

* word-piece
* always lower-cased
* number of tokens: 419684
* number of *unique* tokens: 13985
* `[UNK]` (index `100`)
    * 1854 / 419684
    * 0.441%
* most frequent tokens
    * `[('@', 33437), ('user', 33417), ('.', 21485), ('the', 9130), ('is', 6553), ('to', 6339), ('you', 5492)]`
    * **`@USER` holds a large portion of tokens!**
* punctuation
    * `[('.', 21485), ('#', 5399), ('!', 5099), ("'", 3873), ('?', 3016)]`

## Before & after emoji preprocessing

#### Option 2. Demojize w/ `emoji` library

0. num emojis = 3626
1. number of tokens: 419684 -> 445317
2. number of unique tokens: 13985 -> 14060
3. `[UNK]` ratio
    * 1854 / 419684 -> 25 / 445317
    * 0.441% -> 0.0056%
4. Most frequent tokens
    * `[('@', 33437), ('user', 33417), ('.', 21485), ('the', 9347), (':', 7813), ('_', 7594), ('is', 6558), ('to', 6339), ('you', 5506)]`
    * notice that **(':', 7813), ('_', 7594)** is added

## TODO?

### Emojis
1. Demojize w/ emoji library
2. High-frequency emojis -> add to Bert vocab
3. Low-frequency emojis -> use demojized text

### Hashtags
1. High-frequency hashtags -> add to Bert vocab
2. Low-frequency hashtags -> let it be 


### Other issues
* Dealing `@USER` seems crucial since they sum up to 60k tokens
* Processing hashtags
* OOV ratio is smaller than expected.
    * Handling emojis plays a big role.
* Information from capitalized words
    * As separate features? (possible in other models)
    * Bert lowercases everything, but we can undo this by setting `do_lower_case=False` with `do_wordpiece_only=False`. 
        * Different results expected w/o word-piece tokenization

# 11/20

## DONE
1. Preprocessing
    * Emoji
    * Hashtags
    * consecutive `@USER` limited to 3 occurrences
2. Model
    * BERT pipelining
3. External resources

## TODO
1. ~Preprocessing~
    * ~Numbers~ -> left in original form
        * how are numbers dealt in BERT vocab?
    * ~**Removing stopwords**~ -> NOT APPLIED
        * trained with complete sentence 
        * fine-tuning with processed sentence?
    * ~URL -> http~ -> APPLIED
2. ~Model~
    * BERT tokenizer
        * ~`uncased?` -> loss of information (capitalized words)~
        * other options
    * Fine-tuning strategies
        1. ~fine-tuning all layers~ -> APPLIED
        2. gradual unfreezing (ULM fit) - freeze ~last, freeze ~second to last, ...
        3. retrain BERT LM w/ target text, then fine-tune to target task
            * unlabeled twitter data
            * [Kaggle - Sentiment140 dataset with 1.6 million tweets](https://www.kaggle.com/kazanova/sentiment140)
    * ~**Tuning BERT to baseline performance**~
    * **How do we integrate linguistic features with BERT model?**
        * [[Reinald Kim Amplayo] Rethinking Attribute Representation and Injection for Sentiment Classification](https://arxiv.org/pdf/1908.09590.pdf)
    * **Which model should we choose among different pre-trained models? (Generalized LM)**
        * BERT, ROBERTA, XLNet, ...
    * Other ML models?
    * BERT debug / RNN baseline / ULMFiT training strategy
3. External Resources
    * List-up

## Meeting notes
* Keep in mind that Bert parameters are trained on the Book Corpus, which is inconsistent with twitter data. Some patterns would've never been observed before (e.g. `......`, `UNACCEPTABLE!!!`).
1. ~Preprocessing~
    * Capitalization
        * add `<allcap>`, `<hascap>` tokens to vocab, and attach them before the corresponding tokens
    * Punctuation
        * limit to three consecutive occurrences
2. Training
    * ~Train with 1 batch -> see if it overfits.~
        * If this doesn't work, check data-loading process if labels and data are well-matched.
        * [Good reference for debugging](https://towardsdatascience.com/checklist-for-debugging-neural-networks-d8b2a9434f21)
    * Try tuning hyperparameters such as lr
    * ~Turn off max grad norm (1.0 too extreme)~ -> APPLIED
    * ~Make evaluation functions (accuracy, f1)~
    * Try gradually unfreezing each layer
        * finding the most effective layer for our task. lower layers of BERT - syntactic, upper layers - semantic, discourse-related.
    * Try ROBERTA
        * ~figure out trained dataset~
    * **Error analysis pipelining**
        * print errors. input / output
        * acc, micro f1
        * correct why correct, wrong why wrong?

# 11/26
## DONE
1. Preprocessing
    * Capitalization
        * add `<all_cap>`, `<has_cap>`
    * Punctuation 
        * !?. limited to three consecutive occurrences
2. Model
    1. Debugging BERT classifier
        * `<CLS>` and `<SEP>` token was omitted (cf. `<s>` ... `</s>` in ROBERTA; from `._cls_token`, `_sep_token`)
        * attention mask
    2. Training BERT
        * F1 score - 75%
    3. Adding ROBERTA
        * Not working as expected. 🤔 Try debugging.
3. Etc
* ROBERTA dataset
    * BookCorpus + English Wikipedia (original data used to train BERT) - 16GB
    * CC-News (English portion of CommonCrawl News dataset) - 76GB
    * OpenWebText (reddit) - 38GB
    * Stories (subset of CommonCrawl, story-like style) - 31GB

## TODO
1. Preprocessing
    * **Ablation study!**
    * <has_cap> <all_cap> ratio for each pred-gold combination
    * limit <has_cap> <all_cap> for hashtags
2. Model
    * ROBERTA
        1. Read paper
        2. Debugging
        3. Hyperparameter tuning
    * Avg pooling + max pooling

## Meeting notes
* Data augmentation
    * twitter sexism, racism data
    * hate speech detection dataset
* Experiment w/ increasing data size 
    * gain keeps increasing -> gather more data
    * saturated -> try something else
* Adding linguistic features
    * distinctive style in offensive language
    * ensemble?
    * how to combine features from different sources (BERT + features)
    * ways to utilize lexicon?
