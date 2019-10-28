[jhan014 at SemEval-2019 Task 6: Identifying and Categorizing Offensive Language in Social Media, 2019](https://www.aclweb.org/anthology/S19-2116.pdf)

## Goal
- 

## Method
- BiGRU with **padding at the beginning**. 
- A simple classifier called MSOC, introduced in [Chen, 2012](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=6406271). This uses **an offensive word list**. 

## Contribution
- Revival of simple probabilistic model...
- They compared neural network and probabilistic model by analyzing type 1 and type 2 errors. 

## Limitation
* "Probabilistic" model is simplistic counter and probability is estimated with manually define dictionary, which can be rather arbitrary and expensive. 
* The dictionary has to be created for each task.
* Removed (stop words) and emojis. Every word is replaced into lower-case stemmed form. Is this always advantageous?

## Comment
* RNNs have high recall rate due to unbalanced data. 
* RNNs have hard time predicting "OTH" category in subtask 3. MSOC does better.