## Multimodal Representation Learning using Deep Multiset Canonical Correlation Analysis

#### Table of contents
1. [Introduction to CCA, GCCA and MCCA](#intro)  
    i. [Summary](#summary)  
    ii. [CCA](#cca)  
    iii. [CCA for multiple datasets](#gcca)  
2. [Proposed method: Deep MCCA](#dmcca)  
    i. [Formulation](#formulation)  
    ii. [Algorithm](#algo)  
3. [Performance Evaluation : Affinity measures](#aff)  
4. [Synthetic data experiments](#synth)  
    i. [Data generation](#gendata)  
    ii. [Effect of batch size and embedding dimensions](#effect)  
    iii. [Comparison with a supervised DNN model](#dnn1)  
5. [Real world data experiments](#data)  
    i. [Baseline methods](#baseline)  
    ii. [Noisy MNIST - Latin script](#latin)  
    iii. [Noisy MNIST - Bangla script](#bangla)  
    iv. [Cross-dataset - Train on MNIST, test on Bangla](#cross)  
----------

e
Introduction - Canonical correlation variants : CCA, GCCA and MCCA <a name="intro"></a>
----------
**Summary** <a name="summary"></a>  

We propose Deep Multiset Canonical Correlation Analysis (dMCCA) as an extension to representation learning using CCA when the underlying signal is observed across multiple (more than two) modalities. 
We use deep learning framework to learn non-linear transformations from different modalities to a shared subspace such that the representations maximize the ratio of between- and within-modality covariance of the observations. 
Unlike linear discriminant analysis, we do not need class information to learn these representations, and we show that this model can be trained for complex data using mini-batches.
Using synthetic data experiments, we show that dMCCA can effectively recover the common signal across the different modalities corrupted by multiplicative and additive noise. We also analyze the sensitivity of our model to recover the correlated components with respect to mini-batch size and dimension of the embeddings.
Performance evaluation on noisy handwritten datasets shows that our model outperforms other CCA-based approaches and is comparable to deep neural network models trained end-to-end on this dataset.

**CCA** <a name="cca"></a>   

CCA finds the projection space that maximizes the correlation between two datasets. The mathematical formulation is given below:  

![alt text](https://drive.google.com/uc?id=18kxhRV0rjUCexcnqO2fJ6rqeFFUhPEbj "CCA")

**CCA for more than two datasets** <a name="gcca"></a>  

**Generalized CCA (GCCA)**  
  
![alt text](https://drive.google.com/uc?id=1ugz2QR-TU7g5ptTpuEmIipWmqXQsBv5l "CCA")

**Multiset CCA (MCCA)**  

![alt text](https://drive.google.com/uc?id=1ZCTGrt1aJnoXTI1eTtERGipmaMEIdTr8 "CCA")

Proposed method : Deep Multiset CCA <a name="dmcca"></a>
----------

![drawing](https://docs.google.com/drawings/d/1vn5ZVGcK6NFtNPUuWeo1O11g8p_UhwPe6UasKOwJStk/export/png)

**Deep MCCA formulation** <a name="formulation"></a>  

![alt text](https://drive.google.com/uc?id=16jcHIfdnM_pwa4jlgqZCrnkOvthan0k- "CCA")

**dMCCA Algorithm** <a name="algo"></a>  

![alt text](https://drive.google.com/uc?id=1sZ9Sf5-tmhuHJC4seLCGv4ggGXNLOLPX "CCA")


Performance Evaluation : Affinity measures <a name="aff"></a>   
----------

![drawing](https://docs.google.com/drawings/d/1rG4zJp5uv7Vi62O7_Yo-3bNR50K0uDTjkV6wP1cLMjM/export/png)

Synthetic data experiments <a name="synth"></a>  
----------

In order to evaluate that dMCCA is learning highly correlated components, we generate synthetic observations where the number of common signal components across the different modalities is known. Because the source signal is given, we can build a supervised deep learning model to reconstruct the source signal which provides an empirical upper-bound of performance in our experiments.

**Data generation** <a name="gendata"></a>    

![drawing](https://docs.google.com/drawings/d/16PSmCaMi29Yu0otdckF-trdBu50GKMUap4MB_5sSqHE/export/png)

**Effect of batch size and embedding dimension** <a name="effect"></a>    

![drawing](https://docs.google.com/drawings/d/1zheqCoCEQox9uJPsKC3rvSOIj-_P7V0AiD-278IrnMw/export/png)

We first analyzed the performance of dMCCA algorithm by varying embedding dimension and mini-batch size.
Figure above shows the reconstruction affinity measure R_a and the inter-set affinity measure R_s for these parameters.
Notice that the maximum R_a is achieved for the embedding dimension of 10 (which is the number of correlated components used to generate the data) indicating that the dMCCA retains some notion of the ambient dimension for maximizing correlation between modalities.
The R_s measure consistently decreased with increasing embedding dimension.
Because we estimate covariances in the loss function and use SGD with mini-batches for optimization, we also examine the performance with varying batch sizes. As shown in figure above a mini-batch size greater than 400 gives consistent results. Additionally, these measures were comparable when we used tanh activation function for the layers.

**Comparison with a supervised DNN model** <a name="dnn1"></a>  

We compared the performance of our system with an empirical upper-bound obtained by training a DNN to reconstruct the source signals from the input observations. 
As shown in Table below, and as expected -- the R_a measure for our system is lower than the supervised system. However, the affinity between the modalities for the embeddings from dMCCA is higher than that of the supervised system. This is perhaps the benefit of modelling the between-set covariance over just minimizing the reconstruction error that is common to many deep representation learning methods, as well as DGCCA.

![drawing](https://docs.google.com/drawings/d/1HCRBcJA09SHq9ayCy7P4OyX7CT43tHl4ziMR3sYbJGc/export/png)

Real world data experiments <a name="data"></a>  
----------

**Baseline Experiments** <a name="baseline"></a>  

![alt text](https://drive.google.com/uc?id=1ygWpwp-7i0vlYn1vpDtRrHPxXe6IVMuk "CCA")

**Noisy MNIST** <a name="latin"></a>  
 
**Dataset - 3 modalities**  

![drawing](https://docs.google.com/drawings/d/1b0nZju0T-cVKLt3N3U_7v1up3rRgm5eD1o5os5ooSPY/export/png)

**Performance Comparison**  

![alt text](https://drive.google.com/uc?id=1IorjM1d42X-_wS-x45c3lKtPNRLNfk_F "CCA")

**Clustering performance**  

![drawing](https://docs.google.com/drawings/d/1NKO6IvcguaoUogOf2iIRzR2rHrZOGLli_o-kmEGtQvE/export/png)


**Noisy MNIST - Bangla script** <a name="bangla"></a>  

**Dataset - 3 modalities**  

![drawing](https://docs.google.com/drawings/d/1TSXtE2RD2dlt0Y0nvK62fGNH7tQ7PXX1weXUfNWTr3U/export/png)

**Performance Comparison**  

![alt text](https://drive.google.com/uc?id=1zBjnl_5kXlyB2i9VqYte7_dFMT9tDXbg "CCA")

**Cross-data generalizability - Train on MNIST, test on Bangla** <a name="cross"></a>  

Because the noise types in NMNIST and Bangla digits are similar, we test the performance evaluation for a classification task on the model trained with NMNIST, but evaluate on Bangla digits.

![alt text](https://drive.google.com/uc?id=1EkOq4Ht7i2O4krBgobBOP53pRtJmoneo "CCA")
