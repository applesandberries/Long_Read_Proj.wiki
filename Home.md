# **Design Doc**
***
## Overview

Prokaryotic evolutionary practices make strain identification especially difficult. Horizontal gene transfer allows for the divergence of a sister cell in behavior and genomic makeup. Although it is difficult, it is extremely important. The divergence of a species of bacteria occurs first in divergence at the strain level. Understanding what is a different strain and what is the same is very important for lab practices. In labs analyzing the similarity between differing niches and the interconnectivity of environments is dependent of the interconnectivity of microbial elements. For bacteria species this means understanding the interconnectivity of the family (_Streptococcaceae_), the interconnectivity of the genus (_Streptococcus_), the interconnectivity of the species (_Streptococcus anginosus_), and the interconnectivity on the strain level. Although we have methods of clearly denoting between family, genus, and species, we struggle with the thresholds for strain identification. Currently there are two approaches to strain identification: colony isolation, and genotypic comparison. Colony isolation is adequate for in vitro studies, but it negates the possibility that two colonies may be completely genetically similar or that multiple strains may occur in one colony. Additionally, complete isolation of growth is unlikely to happen outside of a lab setting making this method difficult to apply. Thus, genetic comparison of isolates is a useful method.

In the human body there exists a massive amount of microbes which can help, hurt, or not effect our functions. The body contains many different environmental niches and understanding the connectivity of them can be completed with said strain identification. If the same strain is found in two biological niches, this greatly indicated niche interconnectivity. Previous research as shown the urinary microbiome and the vaginal microbiome share many of the same species and potentially the same strain within this species. This required computational genetic analysis of the isolates from the two microbiomes.

Currently, this is compared using gene level similarity tools such as ANI and MASH. ANI stands for average nucleotide identity and measures the similarity between the coding regions in two sequences. MASH compares k-mers between two sequences, differing from ANI by comparing the entire genome. Because within each species there is a differing capacity for change, there is no set threshold for strain differentiation across the board. However, we can utilize assembly modeling to generate differing combinations of the same strain. By generation a density plot of these comparisons, the range of similarity that a strain should have to itself is specialized for each species. When we want to identify if something is the same strain, we can compare it to this plot and generate the statistical likelihood that it is the same strain.


## Context

Strain identification is key in both medical field (some bacteria have only a few strains that are highly virulent) and in the research field. Because of this importance, previous researches began to create the pervious method for same strain identification. Improvements need to be made considering the implementation of this code process with long read sequencing technologies. Because this method relies on the re-assembly the sequences (which is considerably less variable with long read sequencing technology), it needs to generate a new "control" or self to self comparison plot. Additionally, the previous method is intended to only run for their files in their circumstances, so this project aims to create a pipeline that allows a variety of utilizations for long read strain identification.

## Goals

Our main mission is to allow long read sequences from any bacteria to be compared for same strain identification 

* Generate a soft-coded python and r pipeline for strain comparison - this involves cleaning up original code and transitioning data inbetween two languages

* Statistically announce the likelihood of two strains not being different from one another - there is no way to prove two strains are identical, however we can make an educated assumption

* Assemble long read sequences - parts of this pipeline can be utilized by themselves, including a method for generating assembled long read sequences

* Create non-biased subsampling of long read sequences to reassemble for theoretical comparison - this will be a huge focus of this project and could be used independently for other projects

## Non Goals:

* Genomic analysis and genome quality - we cannot tell you if your reads are good, or what parts of your genome do

* Species comparison - we are not advocating that this be applied at a species level 

* NO generalized threshold - the range of same strain identification is based on the strains implemented and should not be applied to any other data

## Proposed Solution:
The pipeline consists of 3 subsections: Assembly/subsampling, strain comparison, and statistical analysis.<br>
**As of 3/27:** 
- Need to narrow down subsampling technique as this is the most challenging part of the pipeline
- At recommendation of Dr. Wheeler: trying the original assembly technique provided by Dr. Putonti/Banerjee -> try minimap2/miniasm 
- Need to meet with Dr. Banerjee to discuss R scripts/statistics

**1.** Assembly and subsampling of long-reads:
- Assemble input reads
- Directly subsample reads
- Reassemble subsample reads
- Validate subsample to input similarity
	- if not similar modify subsampling and reassemble

**2.** Strain comparison:
- Build density plot of self-self strain comparison
- Compare self-other strains using graphs 

**3.** Statistical analysis:
- ANI calculations

![image](https://github.com/applesandberries/Long_Read_Proj/assets/151463137/bcce45b2-da52-4615-aa4e-862320cccac8)

## Milestones:
| Week | Events | Helen | Alexa | Hailey |
| --- | --- | --- | --- | --- |
| March 11 | 3/13: Design doc due | Design doc<br>Presentation slides | Design doc<br>Presentation slides | Presentation slides |
| March 18 | 3/20: Initial group<br>presentation | Sequence assembly<br>Subsampling | Sequence assembly<br>Subsampling | Understand R scripts, work<br>on soft coding R scripts |
| March 25 | 3/27: Repo check 1 | Try original assembly/Subsampling | work on wiki/readme/Subsampling | Try running R scripts with<br>test data |
| April 1 | 4/3: 5-min progress<br>presentation | Present<br>Stats code development | Stats code development | Stats code development |
| April 8 | 4/10: Repo check 2 | Troubleshooting | Troubleshooting | Troubleshooting |
| April 15 | 4/15: 5-min progress<br>presentation | Troubleshooting<br>final assignments | Present<br>Troubleshooting<br>final assignments | Troubleshooting<br>final assignments |
| April 22 | Final presentation | Present | Present | Present| 
| May 1 | Final project coe due<br>Final app note due | Final adjustments | Final adjustments | Final adjustments |