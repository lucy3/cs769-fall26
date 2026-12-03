---
title: Syllabus
description: "Lecture schedule, slides, readings, and deadlines for CS 769: Advanced Natural Language Processing at UW-Madison, Fall 2026."
layout: default
nav_order: 2
---

# Lectures & Deadlines

Slides will be posted after each lecture. For exact milestone due dates and times, check Canvas. 

This schedule is tentative, especially the topics of later lectures. 

SLP = [Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/) by Dan Jurafsky and James H. Martin.

| # | Date | Topic | Slides | Resources | Deadlines |
|---|------|-------|--------|-------|-------|
| 1 | Sep 2 | Introduction | [PDF]({{ site.baseurl }}/lectures/1-introduction.pdf) | Christopher D. Manning. 2022. [Human Language Understanding and Reasoning](https://www.amacad.org/publication/daedalus/human-language-understanding-reasoning). Daedalus 151(2): 134–145 <br> [Chris Olah's Research Taste Exercises](https://colah.github.io/notes/taste/) <br> [Eugene Vinitsky's Unsolicited Guide](https://emerge-lab.github.io/papers/an-unsolicited-guide-to-good-research.pdf) <br> [Four Categories of Acceptable Papers](https://2022.emnlp.org/blog/Short-Pieces-on-Reviwing/) | - |
| - | Sep 7 | Labor Day (no class) | - | - | - |
| 2 | Sep 9 | Text Representations | [PDF]({{ site.baseurl }}/lectures/2-text-representations.pdf) | SLP ch 2, ch 5 | - |
| 3 | Sep 14 | Language Models and RNNs | [PDF]({{ site.baseurl }}/lectures/3-lms-rnns.pdf) | SLP ch 3, ch 14 | Project groups formed on Canvas. |
| 4 | Sep 16 | Transformers | [PDF]({{ site.baseurl }}/lectures/4-transformers.pdf) | [The Annotated Transformer](https://nlp.seas.harvard.edu/annotated-transformer/) <br> [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) <br> [LLMs from Scratch](https://sebastianraschka.com/llms-from-scratch/) | - |
| 5 | Sep 21 | Pre-training | [PDF]({{ site.baseurl }}/lectures/5-pretraining.pdf) | SLP ch 7 <br> [BERT paper](https://aclanthology.org/N19-1423/) <br> [T5 paper](https://arxiv.org/abs/1910.10683) <br> [GPT-3 paper](https://arxiv.org/abs/2005.14165) | Project Brainstorming Slide due Sept 22 |
| 6 | Sep 23 | **Project Proposal Presentations** | - | - | - | 
| 7 | Sep 28 | Post-training | [PDF]({{ site.baseurl }}/lectures/7-post-training.pdf)  | SLP ch 8, Nathan Lambert's [RLHF Book](https://rlhfbook.com/course). <br> [From Sampling to Reinforce](https://srush.github.io/sampling-to-reinforce/) | - | 
| 8 | Sep 30 | Prompting & Fine-tuning | [PDF]({{ site.baseurl }}/lectures/8-prompting-finetuning.pdf)  | [Scratchpads, Nye et al. 2021](https://arxiv.org/abs/2112.00114) <br> [CoT, Wei et al. 2023](https://arxiv.org/abs/2201.11903) <br> [LoRA, Hu et al. 2021](https://arxiv.org/abs/2106.09685) <br> [QLoRA, Dettmers et al. 2023](https://arxiv.org/abs/2305.14314) | Brainstorming Peer Feedback due Oct 1 | 
| 9 | Oct 5 | Generation | [PDF]({{ site.baseurl }}/lectures/9-generation.pdf) | [Speculative Decoding](https://openreview.net/forum?id=C9NEblP8vS) <br> [Inference-time Algorithms](https://arxiv.org/abs/2406.16838) | Project Proposal due Oct 5 | 
| 10 | Oct 7 | **In Class Assignment I** | - | Covers up to Sept 30's materials. | - | 
| 11 | Oct 12 | Guest Lecture - Rulin Shao | - | [Rulin's website](https://rulinshao.github.io/) | Please fill out mid-term course evaluation! | 
| 12 | Oct 14 | Guest Lecture - Sara Kangaslahti | - | [Sara's website](https://skangasl.github.io/) | - |
| 13 | Oct 19 | Reasoning | [PDF]({{ site.baseurl }}/lectures/13-reasoning.pdf) | [Scaling Test-Time Compute](https://openreview.net/forum?id=4FWAwZtd2n) <br> [Inference Scaling Laws](https://openreview.net/forum?id=j7DZWSc8qu) <br> [s1 paper](https://aclanthology.org/2025.emnlp-main.1025/) <br> [DeepSeek-R1](https://arxiv.org/abs/2501.12948) <br> [GRPO Paper](https://arxiv.org/abs/2402.03300) | - | 
| 14 | Oct 21 | Long Contexts & Experts | [PDF]({{ site.baseurl }}/lectures/14-long-experts.pdf) | [Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/) <br> [FlashAttention](https://arxiv.org/abs/2205.14135) <br> [LongFormer](https://arxiv.org/abs/2004.05150) <br> [Switch Transformers](https://dl.acm.org/doi/10.5555/3586589.3586709) <br> [DeepSeekMoE](https://aclanthology.org/2024.acl-long.70/) <br> [OLMoE](https://openreview.net/forum?id=xXTkbTBmqq) | Midterm Presentation Slides due Oct 25 | 
| 15 | Oct 26 | **Midterm Project Presentations** | - | - | - |
| 16 | Oct 28 | **Midterm Project Presentations** | - | [Common problems in NLP papers](https://aclrollingreview.org/reviewerguidelines#paper-issues) | - | 
| 17 | Nov 2 | Evaluation & Benchmarks | [PDF]({{ site.baseurl }}/lectures/17-eval-benchmark.pdf) | [HELM](https://openreview.net/forum?id=iO4LZibEqW) <br> [Crowdworker Perspectives](https://aclanthology.org/2023.emnlp-main.64/) <br> [Utility is in Eye](https://aclanthology.org/2020.emnlp-main.393/) <br> [MC Eval](https://aclanthology.org/2025.acl-long.169/) <br> [LLM Construct Validity](https://openreview.net/forum?id=mdA5lVvNcU) | Midterm Peer Feedback due Nov 2 | 
| 18 | Nov 4 | Guest Lecture - Mayee Chen | - | [Mayee's website](https://mayeechen.github.io/) | - | 
| 19 | Nov 9 | Guest Lecture - Nishant Balepur | - | [Nishant's website](https://nbalepur.github.io/) | - | 
| 20 | Nov 11 | Retrieval & RAG | [PDF]({{ site.baseurl }}/lectures/20-retrieval.pdf) | [DPR](https://aclanthology.org/2020.emnlp-main.550/) <br> [DrQA](https://aclanthology.org/P17-1171/) <br> [RAG](https://dl.acm.org/doi/abs/10.5555/3495724.3496517) <br> SLP ch 11 | - | 
| 21 | Nov 16 | Language Agents | [PDF]({{ site.baseurl }}/lectures/21-agents.pdf) | [WebArena](https://arxiv.org/abs/2307.13854) <br> [ReAct](https://arxiv.org/abs/2210.03629) <br> [Toolformer](https://arxiv.org/abs/2302.04761) <br> [MemGPT](https://arxiv.org/abs/2310.08560) | - | 
| 22 | Nov 18 | Guest Lecture - Vijay Viswanathan | - | [Vijay's website](https://www.cs.cmu.edu/~vijayv/) | - |
| 23 | Nov 23 | Interpretability | [PDF]({{ site.baseurl }}/lectures/23-interp.pdf) | [CoT Monitoring](https://arxiv.org/abs/2503.11926) <br> [Walk the Talk](https://arxiv.org/abs/2504.14150) <br> [Do Llamas Work in English](https://aclanthology.org/2024.acl-long.820/) <br> [LMs Represent Space and Time](https://arxiv.org/abs/2310.02207) <br> [Toy Models of Superposition](https://transformer-circuits.pub/2022/toy_model/index.html) <br> [ROME](https://arxiv.org/abs/2202.05262) | - |
| 24 | Nov 25 | Guest Lecture - Caleb Ziems | - | [Caleb's website](https://calebziems.com/) | - | 
| 25 | Nov 30 | **In-Class Assignment II** | - | Covers Oct 5 to Nov 23's materials. | - | 
| 26 | Dec 2 | Multimodality | [PDF]({{ site.baseurl }}/lectures/26-multimodal.pdf) | [Vision Transformer](https://arxiv.org/abs/2010.11929) <br> [CLIP](https://arxiv.org/abs/2103.00020) <br> [LLaVA](https://llava-vl.github.io/) <br> [Molmo](https://arxiv.org/abs/2409.17146) | - | 
| 27 | Dec 7 | Safety, Societal Impact, & Fairness | TBD | - | Final Project Report due Dec 7 | 
| 28 | Dec 9 | **Poster Session** | - | - | Poster due Dec 9 | 