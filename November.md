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
    * different ways to finetune
    * difference with its variants
    * debug
    * integrate with data feeder from Hwijeen

## Hwijeen
* Building data loading pipeline
* TODO
    * Convert target variable from string to float
    * logging
    * Deal with test data(without label)
    * Preprocessing function builder using [functools.reduce](https://mathieularose.com/function-composition-in-python/)



