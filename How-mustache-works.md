# Identifying Candidate Sites

For each contig, we use a Poisson distribution to filter out noise. The expected number of softclipped reads per base is calculated as Lambda_Local = max(lambda_background, lambda_1k, lambda_5k, lambda_10k). Additionally, a minimum cutoff of 4 soft-clipped reads at a given site is necessary going forward.