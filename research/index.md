---
title: Research
nav:
  order: 1
  tooltip: Published works
---

# {% include icon.html icon="fa-solid fa-microscope" %}Research

The UCD Cancer Data Lab develops computational approaches to understand how mutations in cancer alter molecular interaction networks and to identify ways to target these alterations therapeutically. Our research spans three main areas:

{% include section.html %}

## Synthetic Lethality in Cancer

Synthetic lethal interactions occur when two genes can be perturbed individually with little fitness consequence, but their combined perturbation results in cell death. In cancer, synthetic lethal interactions can be exploited for targeted therapeutics - targeting a synthetic lethal partner of a tumour suppressor gene can selectively kill tumour cells without harming healthy cells.

A major challenge is that synthetic lethal interactions are highly context-specific - an interaction may be synthetic lethal only in specific cell lines or cancer types. We develop computational approaches to identify robust synthetic lethal interactions that operate across multiple contexts, and machine learning models to predict in what contexts a given gene pair are likely to be synthetic lethal.

{% include section.html %}

## Network Rewiring in Response to Genetic Perturbations

Genes and proteins work in dense interconnected networks. The mutation of one gene in cancer often propagates through molecular interaction networks. For instance, mutation of one protein complex member can alter the abundance of the entire complex. Likewise, mutation of a transcription factor can alter expression of many target genes. We develop integrative approaches to model and predict these downstream effects of mutations in cancer.

{% include section.html %}

## Paralog Compensation and Dependencies in Cancer

Duplicate genes (paralogs) can compensate for each other's loss, allowing cancer cells to tolerate mutations that would otherwise be lethal. We study how this compensation works at the molecular level and how cancer cells become dependent on upregulated paralogs, creating new therapeutic vulnerabilities.

{% include section.html %}

## Publications

{% include search-box.html %}

{% include search-info.html %}

{% include list.html data="citations" component="citation" style="rich" %}
