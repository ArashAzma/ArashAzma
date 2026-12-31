---
title: "Serverless Function Placement with GNN-Conditioned Language Models"
collection: publications
category: manuscripts
permalink: /publication/2026-06-serverless-hgt-qwen
excerpt: 'A Heterogeneous Graph Transformer encodes workflow dependencies and available resources as soft tokens for Qwen3.5-4B, which learns serverless placement decisions through supervised fine-tuning and GRPO.'
date: 2026-06-01
venue: 'Manuscript in preparation (ongoing research, FUM)'
paperurl: ''
citation: 'Izadpanah, S., Azma, A., Abrishami, S., et al. (2026). "Serverless Function Placement with GNN-Conditioned Language Models." <i>In preparation</i>.'
---

Ongoing research with Dr. Saeid Abrishami at Ferdowsi University of Mashhad on placing serverless cloud functions using graph neural networks and large language models.

* Serverless workflows and their execution environment are represented as a heterogeneous graph, with functions, triggers and compute resources as distinct node types.
* A Heterogeneous Graph Transformer (HGT) and a projection layer map the graph to soft tokens in the input space of Qwen3.5-4B, so dependencies need not be described in text.
* Three-stage training: the HGT is pretrained on placement decisions, its representations are aligned with the frozen language model, then Qwen is fine-tuned with LoRA while the HGT is frozen. This reaches approximately 96% F1 on supervised placement.
* Group Relative Policy Optimisation (GRPO) post-training balances cost and latency.
