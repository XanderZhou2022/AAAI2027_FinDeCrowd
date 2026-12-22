<div align="center">

<h1>Financial Evidence Crowding</h1>

<h3>Diagnosing and Mitigating Constraint-Induced Displacement in Retrieval-Augmented Generation</h3>

<p>Yixi Zhou<sup>*</sup>, Jiayi Yin<sup>*</sup>, Fan Zhang, Xiangyi He, and Haipeng Zhang<sup>†</sup></p>

<p><sup>*</sup> Equal contribution &nbsp; · &nbsp; <sup>†</sup> Corresponding author</p>

<p>
  <img src="assets/badges/venue.svg" alt="AAAI 2027 FrontierIR Workshop">
  <a href="https://arxiv.org/abs/2609.35782"><img src="assets/badges/arxiv.svg" alt="arXiv 2609.35782"></a>
  <a href="https://arxiv.org/pdf/2609.35782"><img src="assets/badges/paper.svg" alt="PDF Paper"></a>
  <a href="https://xanderzhou2022.site/AAAI2027_FinDeCrowd/"><img src="assets/badges/project.svg" alt="Project Page"></a>
</p>

<p><strong>FinDeCrowd brings supporting evidence back into the top ten by spotting passages that match the topic but report the wrong period, segment, or metric.</strong></p>

<a href="https://xanderzhou2022.site/AAAI2027_FinDeCrowd/"><img src="assets/overview.png" width="800" alt="FinDeCrowd scores a fixed set of passages, checks financial constraints and nearby competitors, then decides whether to adjust the ranking or preserve the original order."></a>

</div>

## Overview

A question asks for a company’s quarterly revenue. The search engine finds the right figure, but passages about other quarters fill the ten slots available to the assistant. We call this financial evidence crowding. Across 400 FinDER questions with 30 distractors each, passages that conflicted with the question’s constraints pushed supporting evidence down 3.34 positions on average compared with equally challenging passages that respected those constraints.

## Reranking recovered evidence in 53 of 80 crowded cases

On the global FinDER index, 184 questions had supporting evidence in positions 11 through 100 and none in the top ten. Conflicting passages accounted for 80 of those misses. Gated reranking raised Recall@10 from 42.0% to 49.2% across all 571 questions while keeping the same 100 candidates per question.

## Citation

```bibtex
@inproceedings{zhou2026findecrowd,
  title = {Financial Evidence Crowding: Diagnosing and Mitigating Constraint-Induced Displacement in Retrieval-Augmented Generation},
  author = {Zhou, Yixi and Yin, Jiayi and Zhang, Fan and He, Xiangyi and Zhang, Haipeng},
  booktitle = {Second Workshop on New Frontiers in Information Retrieval (FrontierIR) at AAAI 2027},
  year = {2027},
  month = feb,
  address = {Montreal, Canada},
  eprint = {2609.35782},
  archivePrefix = {arXiv},
  primaryClass = {cs.IR},
  url = {https://arxiv.org/abs/2609.35782}
}
```
