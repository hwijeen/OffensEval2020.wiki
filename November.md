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