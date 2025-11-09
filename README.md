# ecological-network-analysis
Graph-Based Modeling of Ecosystem Interactions using NetworkX and Similarity Metrics

# Graph-Based Modeling of Ecosystem Interactions  
### *Identifying Hidden Key Prey and Competitive Predator Relationships*  

**Authors:**  
Nikhil S *(University College Cork)*  
Pablo Ruiz Revilla *(University College Cork)*  
**Programme:** MSc Mathematical Modelling and Machine Learning  
**Date:** November 2025  

---

##  Overview  

This project presents a graph-theoretic analysis of trophic interactions within the **Lough Hyne marine reserve**, modelling predator–prey dynamics through network science.  
Using **directed food-web data**, we develop and apply metrics that quantify both *predator competitiveness* and *hidden prey importance*, extending conventional centrality-based interpretations of ecological networks.

Our analysis introduces two custom formulations:

- **Jaccard-based Predator Competitiveness** – measures overlap in resource use among predators.  
- **Holistic and Hidden Prey Importance (HIP & HHIP)** – quantify the compounded trophic influence of prey across hierarchical levels.

Together, these measures offer a richer perspective on ecological stability and key species identification within complex trophic systems.

---

## Methodology  

### 1. Predator Competitiveness  

Predator competitiveness is computed via a **Jaccard similarity index** derived from the bibliographic coupling matrix \( B = A^T A \), where \( A \) is the predator–prey adjacency matrix.  
This index measures the proportion of shared prey relative to the total prey pool of both predators:

\[
J_{A,B} = \frac{|A \cap B|}{|A \cup B|}
\]

The **Jaccard index** was chosen over cosine similarity because it treats the absence of shared prey (zeros) as true ecological dissimilarity —  
a property that aligns with the concept of *niche separation*.  

Although **Pianka’s Niche Overlap Index** provides a more general framework, Jaccard offers direct interpretability for binary prey–predator relationships.  

---

### 2. Holistic Prey Importance (HIP)  

To assess the broader trophic significance of prey species, we define the **High Importance Prey (HIP)** score as:

\[
HIP(i) = \text{Mean}_{j:j \to i} \left( \frac{a_j}{(k_j^{out})^\gamma} \right)
\]

where \( a_j \) is the Authority Centrality of predator \( j \), and \( k_j^{out} \) represents its out-degree (number of prey).  
The parameter \( \gamma \) controls selectivity: higher values emphasize predators with narrow diets.  
Empirically, \( \gamma = 3 \) produced stable species rankings.

---

### 3. Hidden High-Importance Prey (HHIP)  

Certain prey species are vital to the ecosystem despite having low direct predation.  
To identify such overlooked species, we normalize the HIP score by the prey’s in-degree:

\[
HHIP(i) = \frac{HIP(i)}{k_i^{in}}
\]

This measure highlights *hidden key prey* that sustain predators which themselves are central to the food web — a phenomenon often missed by raw degree or centrality metrics.

---

## Key Insights  

- Several prey species previously considered minor exhibited **high HHIP values**, revealing their indirect but crucial trophic role.  
- **Generalist predators** inflated traditional centrality measures, motivating the introduction of the selectivity-controlled HIP score.  
- The **Jaccard-based competition network** exposed clusters of predators competing for similar prey groups, forming discernible *competitive communities*.  

Visual analyses were performed using `networkx` and `seaborn`, including:
- Heatmaps of predator overlap (bibliographic coupling)
- Prey ranking distributions (HIP/HHIP)
- Network visualizations highlighting key and hidden species

