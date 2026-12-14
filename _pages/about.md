---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a French CNRS engineer working at [Université de Lille](https://www.univ-lille.fr/), in the [Bonsai](https://www.cristal.univ-lille.fr/bonsai/) team. I'm interested in algorithms and datastructures for text indexation, specifically for indexing DNA sequences.

**Keywords:** sequences, text indexation, approximate membership queries, sampling, bioinformatics


(if I just happened to  meet you at a bar, [here is what I do in 5 minutes](/hey_I_just_met_you/).)

My research is motivated by the sheer number of new DNA sequences published each year in SRA, the [Sequence Read Archive](https://www.ncbi.nlm.nih.gov/sra). The Figure 2 of [this paper](https://academic.oup.com/nar/advance-article/doi/10.1093/nar/gkag1159/9051883) includes SRA's size history of 2020-2026: the amount of publicly available data exponentially increases with time. Sequencing experiments are published on SRA and stays there, while we have no way of exploring at scale what content they have.

Background
======
I completed my Ph.D. at [Inria](https://www.inria.fr/en), in [Rennes](https://www.inria.fr/en/inria-centre-rennes-university) University, within the [GenScale](https://team.inria.fr/genscale/) team under the supervision of [Pierre Peterlongo](https://people.rennes.inria.fr/Pierre.Peterlongo/). During my Ph.D., I worked on Bloom filters storing k-mers (words of fixed length k). I developped a method to reduce both the false positive rate, the query time and the size of these filters.

I then held a postdoctoral position in the [Genome Informatics](https://gi.cebitec.uni-bielefeld.de/) at Bielefeld University, during which I worked on reducing the size of datastructures representing sets of k-mers.

At my next position in the SSFA team at [I2BC](https://www.i2bc.paris-saclay.fr/) in Gif-sur-Yvette, I worked on a search engine for k-mers (REINDEER2), and introduced a tradeoff between time and space for plain text k-mer representations.