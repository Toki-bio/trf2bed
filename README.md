Converts tandem repeat finder (TRF) .dat output into standard BED format for genome browser visualization or downstream analysis.

Why: TRF’s native output isn’t directly usable in genomic tools—this script bridges the gap.
How: Run ./trf2bed input.dat; generates input.bed with repeat coordinates, scores, and metadata.
