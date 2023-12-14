# Prompt- and Trait Relation-aware Cross-prompt Essay Trait Scoring
## 정보
* Do et al.
* 2023
* ACL Findings

## Introduction
* encode **prompt-aware essay representation** by essay-prompt attention and utilizing the topic-coherence feature extracted by the topic-modeling mechanism without access to labeled data ; therefore ProTACT model considers the prompt adherence of an essay, even in a cross-prompt setting.
* to facilitate **multi-trait scoring**, the author design trait-similarity loss that encapsulates the correlations of traits.

## Model: ProTACT
* to benefit from both automatically learning essay representations and precisely designed essay features, they combined both approaches.(자동으로 학습된 에세이 표현과 정밀하게 설계된 에세이 특징을 모두 활용하기 위해 두 가지 접근 방식을 결합)
* obtaining the prompt-aware essay representation and extracting the essay features.
* The learned prompt-aware essay representation is concatenated with the pre-extracted essay features, constructing the final essay representation to score.
* The model is trained with loss function that interpolates our trait-similarity loss and MSE.

1. Prompt-aware Essay Representation
   1) Hierarchical structure to encode the essay
      * sentence-level representations -> document-level representation
      * to score multiple traits, they set separate trait-specific layers on top of the shared layers as the baseline model, but with different layer constructions.
      * to obtain prompt-aware essay representation for each trait, they introduce essay-prompt attention.
2. Topic-Coherence Feature
* to complement the existing non-prompt-specific features, in which prompt-related information is entirely excluded, they suggest using the LDA topic modeling mechanism. 
* Looking at the document sets with the number of topics as a hyper-parameter, LDA identifies the topics and topic distributions for each document. 
3. Trait-Similarity Loss