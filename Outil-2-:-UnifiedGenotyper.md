# Overview
This tool uses a Bayesian genotype likelihood model to estimate simultaneously the most likely genotypes and allele frequency in a population of N samples, emitting a genotype for each sample. The system can either emit just the variant sites or complete genotypes (which includes homozygous reference calls) satisfying some phred-scaled confidence value
* NB1 : The caller can be very aggressive in calling variants in order to be very sensitive, so the raw output will contain many false positives. We use extensive post-calling filters to eliminate most of these FPs. See the documentation on filtering (especially by Variant Quality Score Recalibration) for more details.
* NB2 : This tool is able to handle almost any ploidy (except very high ploidies in large pooled experiments); the ploidy can be specified using the -ploidy argument for non-diploid organisms.

**Downsampling settings**
This tool applies the following downsampling settings by default.
Mode: BY_SAMPLE
To coverage: 250

**Window size**
This tool uses a sliding window on the reference.
Window start: -200 bp before the locus
Window stop: 200 bp after the locus