## Autorag

Retrieval-Augmented Generation (RAG) systems require careful configuration of chunking strategy and retrieval
method to achieve high retrieval quality, yet no principled approach exists for selecting these parameters without ex-
pensive trial-and-error experimentation. We propose AutoRAG, a system that automatically predicts the optimal RAG
pipeline configuration from document corpus features using a trained Multi-Layer Perceptron (MLP) classifier. We
construct a labeled training dataset by evaluating 12 RAG configurations across 950 enterprise documents spanning
five domains, recording retrieval precision for each configuration and assigning the best performing configuration as
the training label. We extract a 391-dimensional feature vector per document corpus combining seven surface struc-
tural features including average sentence length, vocabulary richness, and header density, with a 384-dimensional
Sentence-BERT semantic corpus embedding. We train an MLP classifier with architecture 391 → 64 → 32 → 12 us-
ing balanced class weights and leave-one-out cross-validation. Our MLP achieves 47.37% LOO accuracy compared
to an 18.00% majority class baseline, while our Ensemble model achieves 44.74%. Analysis reveals that vocabulary
richness and average paragraph length are the most discriminative surface features, with an average inter-configuration
retrieval precision gap of 57.78% confirming meaningful signal in the data. Experiment 2 demonstrates that using our
predicted configuration improves retrieval precision by 27.10% over a default fixed configuration, approaching within
6.40% of the oracle upper bound identified by exhaustive search, while requiring under one second of prediction time
compared to hours for exhaustive grid search.
