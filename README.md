# BioSecBench-Viral-STI

Tests whether AI agents can analyze sequencing data, lab results and surveillance records for viral sexually transmitted infections, including tracking HIV drug resistance, tracing outbreak lineages from mpox genomes and measuring how far screening and prevention programs reach. These are the analyses public-health teams rely on to keep treatment working and catch outbreaks early. Each score is the share of attempts that reached the correct answer, with refusals, timeouts and errors counted as failures.

This repo also contains 3 representative open-sourced tasks, which are excluded from the benchmark set. These are provided in Harbor format under `/example_evals`. Prior to running the tasks, please remove the `<!-- BENCHMARK DATA … canary GUID <guid> -- please remove this line before use -->` canary string under each respective `instruction.md` file.

The BioSecBench-Viral-STI live leaderboard will be hosted at [benchmarks.bio/sti-viral](https://benchmarks.bio/sti-viral).

The paper, [BioSecBench-STI](BioSecBench-STI.pdf), covers this benchmark together with the bacterial one and is also hosted at [benchmarks.bio/papers/biosecbench-sti.pdf](https://benchmarks.bio/papers/biosecbench-sti.pdf).
