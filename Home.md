**Welcome to the hierarchical-attention-model wiki!**

This repo implemented the hierarchical attention networks proposed by Zichao Yang et.al (paper: Hierarchical Attention Networks for Document Classification)

The following image is taken from their paper, which reflects the hierarchical attention network architectures:
![](https://github.com/triplemeng/hierarchical-attention-model/blob/master/images/hier-atten-net.png)

It mainly consists of 4 parts(from bottom to top): a word sequence layer, a word-level attention layer, a sentence encoder, and a sentence-level attention layer. 

The whole idea is based on the following observation: each document(in our case, it's the IMDB review) is composed of several sentences. And each sentence plays a different role in determining the document's class(in our case, it's the sentiment). Some are more relevant than others. Similarly, each sentence is composed of a few words, and each word has a different weight in what the sentence means.


