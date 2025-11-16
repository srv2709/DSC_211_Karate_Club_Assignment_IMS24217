# Recursive Spectral Modularity Partitioning - Karate Club Network

**Student:** Saurabh Kumar Singh
**Roll Number:** IMS24217
**Course:** DSC 211 - Network Analysis

## Overview

This project explores community detection in social networks using recursive spectral modularity partitioning. I analyzed Zachary's Karate Club, a classic dataset from network science representing friendships in a university karate club that split into two factions in 1977.

The assignment focuses on understanding how mathematical concepts like spectral methods translate into working algorithms, and how community structure influences centrality metrics.

## Dataset: Zachary's Karate Club

The network consists of:
- 34 members (nodes)
- 78 friendships (edges)
- Historical split: Two groups formed due to administrative dispute
- Significance: Benchmark dataset in community detection research

## Methodology: Spectral Modularity Approach

The algorithm works in 5 key steps:

1. **Build Modularity Matrix:** B[i,j] = A[i,j] - (k_i * k_j) / (2m)
   - A = adjacency matrix
   - k_i, k_j = node degrees
   - m = total edges

2. **Eigenvalue Decomposition:** Find leading eigenvector of B
3. **Partition:** Split nodes by eigenvector sign
4. **Calculate Gain:** ΔQ = modularity improvement from split
5. **Recurse:** Apply on each community if ΔQ > 0

## Key Findings

### Communities Detected

After 2 iterations:
- Community 1: 18 nodes
- Community 2: 4 nodes
- Community 3: 12 nodes

The first split perfectly separates the two factions that actually formed in 1977!

### Central Nodes (by degree centrality)

1. Node 33 (Admin): 0.5152
2. Node 0 (Instructor): 0.4848
3. Node 32: 0.3636
4. Node 2: 0.3030
5. Node 1: 0.2727

Nodes 0 and 33 - the actual instructor and administrator - remain most central.

### Metric Evolution Insights

- **Degree:** Stays constant (depends on edges, not communities)
- **Betweenness:** Most dynamic - boundary nodes lose importance when communities form
- **Closeness:** Moderate changes for peripheral nodes
- **Clustering:** Relatively stable local property

## What This Teaches Us

1. Network structure isn't obvious - algorithms find hidden patterns
2. Node importance depends on community position
3. Recursive partitioning reveals hierarchical structure
4. Diminishing returns in ΔQ show we've found main structure

## How to Use

### Setup
```bash
pip install networkx numpy matplotlib pandas scipy
```

### Run
```bash
jupyter notebook karate_club_community_detection.ipynb
```

The notebook runs top-to-bottom without manual edits.

## Files

- `karate_club_community_detection.ipynb` - Main analysis
- `README.md` - This file

## Technical Details

**Core Functions:**
- `compute_modularity_matrix()` - Build B matrix
- `spectral_partition()` - One partition step
- `recursive_spectral_partitioning()` - Main loop
- `compute_node_metrics()` - Calculate centrality measures
- `visualize_communities()` - Network visualization
- `plot_metric_evolution()` - Track metrics over time

## Learning Outcomes

✓ Spectral graph theory applied to real data
✓ Community detection algorithms in action
✓ How network structure affects node importance
✓ Building and testing network algorithms
✓ Visualization of complex data

## References

- Zachary (1977): "An information flow model for conflict and fission in small groups"
- Newman & Girvan (2004): "Finding and evaluating community structure in networks"
- NetworkX Documentation: https://networkx.org/

## Notes

- Actual 1977 split matches algorithm's first partition - validates approach
- Methods scale to much larger networks
- Real applications need careful validation
- Different modularity definitions exist for variations

---

**Created:** November 2025
**For:** DSC 211 Assignment
