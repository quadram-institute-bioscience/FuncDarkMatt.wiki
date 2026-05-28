# Step 6: Mapping File Usage Guidelines

Step 5 produces three output files. Each represents a different balance between **confidence** and **coverage**. This page explains what each file contains, what makes it distinct, and which one is appropriate for your analysis.

---

## The Three Output Files

### 1. `RXN_GF-ECbasedMapping.txt` — EC-Number Based

Reactions in this file were assigned to gene families **exclusively through EC numbers**. A reaction was included here only when its EC number matched a UniRef90 cluster in the database.

**Use this file when:**
- You need the highest-confidence assignments
- Your downstream analysis is sensitive to false positives
- You are comparing functional profiles across many samples and consistency matters more than coverage

**What you give up:** Reactions that lack EC annotations — or whose EC numbers are absent from the UniRef90 database — will not appear here.

---

### 2. `RXN_GF-ECplusExactPFAMsetbasedMapping.txt` — EC + Exact Pfam Set Based

This file combines two strategies applied in strict priority order:

1. **EC propagation** (same as File 1)
2. For reactions that had **no EC hit**, an attempt is made using the **exact set of Pfam domain IDs** associated with the catalysing proteins

A reaction enters this file either via EC or via an exact Pfam match — never both for the same reaction ID. The Pfam matching is "exact": all Pfam domains in the set must match, not just some of them.

**Use this file when:**
- You want broader coverage than EC-only, but still want controlled specificity
- Your reactions of interest are well-characterised at the domain level (e.g. enzymes with conserved Pfam signatures)
- You are willing to accept that Pfam-derived assignments carry slightly more uncertainty than EC-derived ones

**What you give up:** Reactions whose catalysing proteins have no Pfam annotation, or whose Pfam set does not exactly match any cluster in the database, are still excluded.

---

### 3. `RXN_GF-all` — EC + Exact Pfam Set + Protein Accession Based

This file represents **maximum coverage**. It is built from all three strategies applied in cascade:

1. EC propagation
2. Exact Pfam set matching (on EC residuals)
3. Direct protein accession lookup (on Pfam residuals)

Reactions that could not be resolved by EC or Pfam are assigned using the raw protein accession numbers from BioCyc. This last tier is the least specific: it maps a reaction to whichever gene families those proteins belong to, regardless of domain structure.

**Use this file when:**
- Coverage is the priority and you want as many reactions annotated as possible
- You are doing exploratory analysis or building broad functional profiles
- You understand that the protein-accession tier introduces more noise and are prepared to handle it downstream (e.g. by filtering on mapping tier or confidence scores)

**What you give up:** Precision. The third tier does not verify biochemical logic — it simply asks "which gene families contain a protein known to catalyse this reaction?"

---

## At a Glance

| File | Mapping strategies used | Confidence | Coverage |
|------|------------------------|------------|----------|
| `RXN_GF-ECbasedMapping.txt` | EC only | Highest | Lowest |
| `RXN_GF-ECplusExactPFAMsetbasedMapping.txt` | EC → Exact Pfam | High | Moderate |
| `RXN_GF-all` | EC → Exact Pfam → Protein accession | Moderate | Highest |

Each file is a **strict superset of the one above it**: every reaction in File 1 also appears in File 2, and every reaction in File 2 also appears in File 3.

---

## Which File Should I Choose?

**Start with `RXN_GF-ECbasedMapping.txt`** if your analysis requires well-established biochemical links and your reactions of interest are broadly annotated with EC numbers.

**Move to `RXN_GF-ECplusExactPFAMsetbasedMapping.txt`** if EC-only leaves too many reactions unannotated and your proteins carry reliable Pfam signatures.

**Use `RXN_GF-all`** if you need the broadest possible reaction space, accept a higher false-positive rate, or are in early exploration where missing a reaction is costlier than including a spurious one.

---

**Previous:** [Step 5 — Aggregating Multi-Species Mappings](Step-5-Aggregating-Multi-Species-Mappings)