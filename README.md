# Primer Design for Human HMBS Gene

## Overview
This repository presents the design and validation of a PCR primer pair targeting the
human **HMBS (Hydroxymethylbilane Synthase)** gene. The project was completed as part of
a practical module focused on **target enrichment, primer specificity, and
Next-Generation Sequencing (NGS) fundamentals**.

Primer design was performed using **NCBI Primer-BLAST**, ensuring optimal amplification
conditions and high specificity within the human genome.

---

## Gene Information
- **Gene name:** HMBS (Hydroxymethylbilane Synthase)
- **Organism:** Homo sapiens
- **Reference transcript:** NM_000190.4
- **Gene type:** Housekeeping / metabolic gene involved in heme biosynthesis

---

## Primer Design Strategy
Primer design followed standard PCR and NGS-compatible guidelines:

- Target melting temperature (Tm): ~60 °C  
- GC content range: 40–60%  
- Primer length: 18–24 bp  
- Amplicon size: 80–200 bp  

These parameters ensure efficient amplification, minimal primer-dimer formation,
and compatibility with downstream sequencing workflows.

---

## Designed Primer Pair

### Forward Primer
- Sequence (5′ → 3′): `CTACTTTCCAAGCGGAGCCA`
- Length: 20 bp  
- Tm: 60.04 °C  
- GC content: 55%

### Reverse Primer
- Sequence (5′ → 3′): `CCCTGTGGTGGACATAGCAA`
- Length: 20 bp  
- Tm: 59.67 °C  
- GC content: 55%

### Expected PCR Product
- **Amplicon size:** 199 bp

---

## Specificity Analysis
Primer specificity was evaluated using **Primer-BLAST against the human genome
(taxid:9606)**. The primers specifically amplify the HMBS gene and its transcript
variants. No off-target amplification of unrelated human genes was detected.

Amplification across multiple HMBS transcript variants is expected and acceptable
for housekeeping genes.

---

## Conclusion
The designed primer pair satisfies all required criteria for PCR amplification,
including optimal melting temperature, GC content, primer length, product size,
and genomic specificity. These primers are suitable for PCR-based experiments and
serve as a reliable example of primer design for NGS-related applications.

---

## Tools Used
- NCBI Gene Database  
- NCBI Primer-BLAST  

---

## Academic Context
This project was completed as part of a hands-on assignment to develop practical
skills in primer design, specificity analysis, and preparation for NGS workflows.
