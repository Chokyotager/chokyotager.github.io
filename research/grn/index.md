---
layout: paper
permalink: /research/grn/
title: "Gated Relay Networks"
seo_title: "Gated Relay Networks: Dual-Lag Delta Rules for Linear-Time Sequence Modelling — Hilbert Lam"
subtitle: "Dual-lag delta rules for linear-time sequence modelling"
authors_display: "Hilbert Yuen In Lam"
venue_display: "Independent Researcher · December 2026"
date: 2026-12-16
author_profile: false
description: "Gated Relay Networks (GRN) combine Lag-1 Relay and Lag-0 Semantic head banks inside a shared linear-time delta recurrence, achieving 25.66 validation PPL at 1B tokens, stable 32× extrapolation to 32K, and 3.05× Transformer training throughput at 65K."
excerpt: "Gated Relay Networks (GRN) combine Lag-1 Relay and Lag-0 Semantic head banks inside one symmetric-erase, decoupled-write linear-time delta recurrence."
abstract_text: "Recurrent language models compress context into fixed-size associative memory. This work introduces Gated Relay Networks (GRN), which combine heads that associate successive tokens with heads that associate features at the same position, retaining O(N) sequence processing time and O(1) recurrent state memory during autoregressive decoding. Controlled ablations show that mixing these alignments improves language modelling over either alignment alone. At 125M parameters and 300M training tokens, GRN reduces validation perplexity by 0.495 ± 0.017 across three paired seeds relative to a readout-matched shifted-key baseline. Causal interventions reveal complementary contributions to successor recall and general language modelling. After training on one billion tokens, GRN achieves validation perplexity of 25.66, compared with 26.65 for a Transformer and 26.82 for Gated DeltaNet-2. GRN maintains stable perplexity through 32K tokens and achieves 3.05× the training throughput of a compiled Transformer at 65K, although distance-controlled retrieval becomes negligible by 8K."
og_image: "/research/grn/fig1_architecture.png"
og_image_width: 2200
og_image_height: 1161
og_image_alt: "Gated Relay Network architecture combining Lag-1 Relay and Lag-0 Semantic head banks in a decoupled delta recurrence"
code_url: "https://github.com/Chokyotager/GatedRelayNet"

citation_title: "Gated Relay Networks: dual-lag delta rules for linear-time sequence modelling"
citation_author: "Lam, Hilbert Yuen In"
citation_author_orcid: "0000-0001-6129-2703"
citation_publication_date: "2026/12"
citation_pdf_url: "https://hilbertlam.com/research/grn/paper.pdf"
citation_abstract_html_url: "https://hilbertlam.com/research/grn/"
citation_doi: "10.5281/zenodo.25278459"
citation_keywords: "Gated Relay Networks, linear-time sequence modelling, delta rule, recurrent language models, linear attention, long-context extrapolation, associative memory"
citation_language: "en"

paper_links:
  - label: "Paper"
    url: "/research/grn/paper.pdf"
    icon: "fas fa-file-pdf"
    primary: true
  - label: "GitHub"
    url: "https://github.com/Chokyotager/GatedRelayNet"
    icon: "fab fa-github"
    external: true
  - label: "Zenodo"
    url: "https://doi.org/10.5281/zenodo.25278459"
    icon: "ai ai-zenodo"
    external: true
  - label: "BibTeX"
    url: "#citation"
    icon: "fas fa-quote-right"
---

## Abstract

Recurrent language models compress context into fixed-size associative memory. This work introduces **Gated Relay Networks (GRN)**, which combine heads that associate successive tokens with heads that associate features at the same position, retaining $O(N)$ sequence processing time and $O(1)$ recurrent state memory during autoregressive decoding. Controlled ablations show that mixing these alignments improves language modelling over either alignment alone. At 125M parameters and 300M training tokens, GRN reduces validation perplexity by $0.495 \pm 0.017$ across three paired seeds relative to a readout-matched shifted-key baseline. Causal interventions reveal complementary contributions to successor recall and general language modelling. After training on one billion tokens, GRN achieves validation perplexity of 25.66, compared with 26.65 for a Transformer and 26.82 for Gated DeltaNet-2. GRN maintains stable perplexity through 32K tokens and achieves $3.05\times$ the training throughput of a compiled Transformer at 65K, although distance-controlled retrieval becomes negligible by 8K.

## Architecture

Standard linear-time delta-rule layers force every head to bind keys and values at a single temporal alignment: either same-step pairs $(k_t, v_t)$ (Lag-0) for local feature association, or shifted pairs $(k_{t-1}, v_t)$ (Lag-1) for direct single-layer successor induction ($A \to B$). **GRN partitions each layer's heads across both alignments inside one shared linear-time recurrence.**

<figure class="paper-figure">
  <img src="/research/grn/fig1_architecture.png" width="2200" height="1161" decoding="async" alt="Figure 1: Gated Relay Network layer dataflow and decoupled delta recurrence">
  <figcaption><strong>Figure 1.</strong> Gated Relay Networks combine Lag-1 Relay ($H_r$) and Lag-0 Semantic ($H_s$) head banks inside a single batched chunkwise WY recurrence. Both banks share identical tensor shapes and the same decoupled delta update, pairing a non-expansive symmetric rank-one erase contraction ($0 \preceq I - \beta_t k_{w,t} k_{w,t}^\top \preceq I$) with low-rank $[q_t, v_t]$-conditioned channel-wise value gating.</figcaption>
</figure>

After linear projection, a causal 4-tap depthwise convolution, and $L_2$ normalisation, half of the heads form the **Lag-1 Relay bank** (writing shifted key–value pairs $k\_{w,t} = \hat{k}\_{t-1}$ with a gated query/key readout blend) while the other half form the **Lag-0 Semantic bank** (writing aligned pairs $k\_{w,t} = \hat{k}\_t$ with query readout). Because both banks share the same scalar-key transition structure, they execute together in a single fused Triton chunkwise WY solve in $O(N)$ time with bounded recurrent state norms.

## Key results

<div class="paper-table-wrap">
  <table class="paper-table">
    <thead>
      <tr>
        <th>Metric</th>
        <th>GRN</th>
        <th>Transformer</th>
        <th>GDN-2</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Validation PPL (1B tokens)</td>
        <td><strong>25.66</strong></td>
        <td>26.65</td>
        <td>26.82</td>
      </tr>
      <tr>
        <td>32K PPL (32&times; extrapolation)</td>
        <td><strong>24.16</strong></td>
        <td>793.46</td>
        <td>25.43</td>
      </tr>
      <tr>
        <td>WikiText-103 PPL</td>
        <td><strong>50.95</strong></td>
        <td>51.44</td>
        <td>55.14</td>
      </tr>
    </tbody>
  </table>
</div>
<p class="paper-table-note">125M parameters, 1.00B FineWeb-Edu tokens ($L_{\text{train}} = 1{,}024$, seed 42; lower is better). Unmodified RoPE Transformer diverges at 32K, whereas both GRN ($\|S\|_F = 156.2$) and GDN-2 ($\|S\|_F = 13.5$) maintain bounded state norms.</p>

<div class="paper-callout">
  <p><strong>Controlled multi-seed replication &amp; functional specialisation.</strong> At 125M parameters and 300M tokens across three paired seeds, GRN lowers validation perplexity by <strong>0.495 &plusmn; 0.017</strong> relative to a readout-matched All-Relay baseline, and achieves <strong>33.87 &plusmn; 0.04</strong> PPL compared with 36.10 &plusmn; 0.31 for Transformer and 36.25 &plusmn; 0.19 for GDN-2. Bank-zeroing interventions confirm complementary roles: ablating Relay heads collapses successor recall (95.3% &rarr; 53.9% at 1B) and disproportionately degrades induction, whereas ablating Semantic heads causes larger early-layer general language-modelling loss.</p>
</div>

## Scaling and efficiency

GRN sustains lower perplexity throughout the 1B-token training trajectory, extrapolates monotonically to 32K tokens with bounded state norms, and delivers nearly flat training throughput through 65K tokens using fused Triton kernels.

<figure class="paper-figure">
  <img src="/research/grn/fig3_scaling.png" width="2200" height="691" loading="lazy" decoding="async" alt="Figure 3: 1B-token scaling, 32x extrapolation, and Triton training throughput up to 65K tokens">
  <figcaption><strong>Figure 3.</strong> (a) 125M validation perplexity through 1.00B FineWeb-Edu tokens (seed 42). (b) 32&times; length extrapolation to 32K tokens: GRN (24.16) and GDN-2 (25.43) improve monotonically while unmodified RoPE diverges (793.46). (c) Compiled Triton training throughput on an RTX 4080 SUPER with gradient checkpointing: GRN overtakes compiled SDPA Transformer by $L = 8\text{K}$ and reaches <strong>1.92&times;</strong> at 32K (36.2k vs. 18.8k tok/s) and <strong>3.05&times;</strong> at 65K (36.1k vs. 11.8k tok/s).</figcaption>
</figure>

## Limitations

* **Scale and downstream scope.** Pretraining is evaluated up to 125M parameters and 1.00B tokens (11.43 tokens per non-embedding parameter), with single-seed 1B scaling. Along the 1B trajectory, GRN's perplexity lead narrows relative to Transformer (&minus;2.22 &rarr; &minus;0.99 PPL) and GDN-2 (&minus;2.39 &rarr; &minus;1.16 PPL); average zero-shot accuracy is effectively tied (46.9% vs. 47.0% for Transformer), LAMBADA trails Transformer (15.4% vs. 18.0%), and a smaller 12M-parameter sweep favours coupled All-Relay over Dual-Lag.
* **Capacity and decode-latency trade-offs.** Partitioning heads halves single-layer Lag-1 recall capacity (reducing 2-layer synthetic MQAR-64 from 96.8% to 68.8%), symmetric contractions prioritise numerical stability over non-abelian state tracking, and single-sequence decoding ($B = 1, t = 32\text{K}$) currently runs slower than SDPA Transformer (67.8 vs. 133.8 tok/s).
* **Effective retrieval horizon.** Stable perplexity at 32K should not be conflated with 32K associative recall. When trained at $L_{\text{train}} = 1{,}024$, identical-suffix perplexity gains saturate by 2K&ndash;4K and distance-controlled retrieval decays to negligible levels by 8K across every evaluated recurrent architecture.

<figure class="paper-figure">
  <img src="/research/grn/fig4_retrieval.png" width="2200" height="741" loading="lazy" decoding="async" alt="Figure 4: Identical-suffix context gain and distance-controlled retrieval decay across context lengths">
  <figcaption><strong>Figure 4.</strong> Long-context diagnostics separating numerical stability from usable long-range memory. (a) Packed identical-suffix cross-entropy gain vs. 1K saturates by 4K for both GRN and GDN-2. (b) Distance-controlled spaced-retrieval gain falls below 0.005 nats by 4K and becomes negligible by 8K across all evaluated recurrent checkpoints.</figcaption>
</figure>

## Citation

If you find this work useful, please cite the preprint:

<div id="citation" class="bibtex-box">
  <div class="bibtex-box__header">
    <span>BibTeX</span>
    <div class="bibtex-box__actions">
      <a class="bibtex-box__download" href="/research/grn/citation.bib" download>Download <code>citation.bib</code></a>
      <button type="button" class="bibtex-copy-btn" id="copy-bibtex-btn" aria-label="Copy BibTeX to clipboard">Copy</button>
    </div>
  </div>
  <pre><code id="bibtex-entry">@misc{lam2026gatedrelaynetworks,
  title        = {Gated Relay Networks: dual-lag delta rules for linear-time sequence modelling},
  author       = {Lam, Hilbert Yuen In},
  year         = {2026},
  month        = dec,
  doi          = {10.5281/zenodo.25278459},
  url          = {https://hilbertlam.com/research/grn/},
  note         = {Preprint}
}</code></pre>
</div>

<script>
(function () {
  var btn = document.getElementById("copy-bibtex-btn");
  var code = document.getElementById("bibtex-entry");
  if (!btn || !code) return;
  btn.addEventListener("click", function () {
    var text = code.textContent;
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(text).then(function () {
        btn.textContent = "Copied!";
        setTimeout(function () { btn.textContent = "Copy"; }, 1800);
      });
    } else {
      var area = document.createElement("textarea");
      area.value = text;
      document.body.appendChild(area);
      area.select();
      document.execCommand("copy");
      document.body.removeChild(area);
      btn.textContent = "Copied!";
      setTimeout(function () { btn.textContent = "Copy"; }, 1800);
    }
  });
})();
</script>
