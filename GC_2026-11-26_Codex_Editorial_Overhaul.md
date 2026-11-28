# Comprehensive editorial overhaul for Codex
## Spectral Stability of Balanced Five-Cycle Blow-Ups — Graphs and Combinatorics

Review target: November 26, 2026 manuscript. Editorial recommendation: revise before submission. Research significance: the stated results have first-quintile potential for this venue, but that ranking is not established. Technical objective: preserve the mathematics while making each proof motivated and readily reconstructible. This document contains the complete 93-item editorial revision specification, including replacement prose. No mathematical verification was undertaken.

# PART I — MASTER INSTRUCTIONS TO CODEX

## 1. Purpose of this revision

You are revising Spectral Stability of Balanced Five-Cycle Blow-Ups, intended for submission to Graphs and Combinatorics.

This is not an ordinary copyediting exercise. It is a comprehensive reconstruction of the manuscript's mathematical exposition, while preserving its established mathematical content.

The paper's stated contribution is considerable, but the present manuscript does not consistently communicate that contribution with the accessibility, intellectual motivation and mathematical pacing it deserves.

The revised manuscript should accomplish two things:

- During a quick first reading, the editor should understand the problem, why it matters, the limitations of previous results, exactly what has been accomplished, and why the work represents substantive progress.
- During a careful technical reading, a mathematician should understand why each object is introduced, what each argument accomplishes, how the individual estimates fit together, and how the main theorem emerges.

Write for a mathematically mature reader who knows standard linear algebra and graph theory but may have no specialist background in cone geometry, Fourier energy methods, nonnegative matrix factorizations or graph stability.

The introductory exposition should be exceptionally accessible. The technical sections should remain rigorous, but conversational in the traditional mathematical sense: one mathematician explaining a discovery to another.

The goal is to simplify the reading experience, not the mathematics.

## 2. Non-negotiable constraints

Preserve the existing theorem statements, hypotheses, mathematical conclusions, constants, equality families, proof arguments, exceptional cases and claims of optimality.

Do not introduce new results or applications. Do not silently repair or modify mathematics during the editorial overhaul. Any independently identified mathematical issue belongs in the separate production-stage review.

Do not replace precise technical terminology with informal terminology where precision is needed. Instead, explain the meaning of the technical terminology before relying on it.

Do not inflate the research contribution through adjectives such as “groundbreaking,” “remarkable,” “fundamental breakthrough,” or “unprecedented.” Demonstrate the significance through a precise comparison of what was known and what the paper now establishes.

Do not reduce mathematical density by shrinking the font, narrowing margins, suppressing proof steps or arbitrarily relocating essential mathematics to an appendix.

Do not expand every sentence indiscriminately. Add explanation where a reader genuinely needs it, and eliminate repetitive commentary that does not advance understanding.

## 3. Standing academic standard

Apply the following standard throughout production:

- Include this standard in every future manuscript research, revision, review, and production prompt, including prompts intended for a fresh web Pro chat. Do not assume that another chat inherits these instructions.
- Assess significance candidly: make the problem, reason it matters, nearest published results, precise new contribution, and actual limitations easy to identify. Improve the narrative without inflating novelty, applications, generality, or publication prospects.
- Write for a mathematically mature postdoctoral reader who may not specialize in the subject. Use standard terminology, define essential specialist terms before use, and avoid obscure, invented, or promotional labels.
- Use Boyle and N'Diaye's exposition and mathematical pacing, together with suitable published BLMS papers, as benchmarks when relevant. Identify and inspect the actual benchmark sources; do not invent a comparison or copy their wording. A benchmark's venue does not determine the submission venue.
- Keep mathematical density absorbable. Give motivation before technical definitions, a clear theorem and proof roadmap, short explanatory transitions, and useful small examples. Break long calculations into meaningful steps and allow appropriate space between arguments and displays. Preserve all hypotheses, proofs, singular cases, and mathematical precision; do not achieve brevity by shrinking type or hiding essential arguments.
- Review significance/narrative and rendered reading density separately from mathematical correctness. Inspect the actual compiled PDF when producing a manuscript. State what was checked and any remaining reader burden honestly. Journal requirements and the mathematics govern formatting; do not force an arbitrary page count or literal imitation of another paper.

# PART II — THE MATHEMATICAL STORY THE PAPER MUST TELL

The current manuscript contains the ingredients of a compelling story, but they are distributed across the introduction and technical sections. In particular, the closest prior work appears too late, and the independent value of the rounding theorem is not fully developed in the opening (original pp. 4–6).

The entire paper should revolve around the following question:

**How much information about the structure of a graph can be recovered from just two of its adjacency eigenvalues?**

The reader should be led naturally through the following progression.

1. A classical starting point: The adjacency spectrum distributes a total squared energy equal to twice the number of edges.
2. The extremal question: What is the largest fraction of this energy that can be concentrated in the two most negative eigenvalues?
3. The sharp answer: Balanced five-cycle blow-ups are precisely the nonempty extremizers.
4. The structural advance: A graph whose two negative modes nearly attain the bound must be close, in edge-edit distance, to this structure or to the empty graph.
5. The broader mathematical methods: A planar Gram-matrix stability theorem and an independently applicable weighted graph-template rounding theorem explain this phenomenon.

This is the intellectual progression that must guide the revision.

The principal result is not merely that a certain number involving the golden ratio appears in an eigenvalue inequality. It is that an extremal spectral condition identifies a concrete combinatorial structure, even approximately.

That distinction should be unmistakable in the title, abstract, introduction and concluding discussion.

# PART III — TITLE, ABSTRACT AND INTRODUCTION

These are the highest-priority changes. The editor's first impression will depend disproportionately on these pages.

## R1-P1-001 — Replace or strengthen the title

Current title: Spectral Stability of Balanced Five-Cycle Blow-Ups

The present title identifies the extremal structure but conceals the general spectral problem. It could give the impression that the paper studies the stability of graphs already known to be five-cycle blow-ups.

Recommended replacement:

**The Two Most Negative Adjacency Eigenvalues: Sharp Bounds and Five-Cycle Stability**

This title communicates the problem, the extremal result and the structural conclusion without overstating the contribution.

## R1-P1-002 — Replace the entire abstract

The present abstract is mathematically informative, but it reads too much like an inventory of results and proof techniques. Its strongest idea is the recovery of combinatorial structure from limited spectral information.

Use the following replacement, adapting notation to the journal's LaTeX conventions:

> The sum of the squared adjacency eigenvalues of a graph equals twice its number of edges. We ask how much of this total can be concentrated in the two most negative eigenvalues, and what this reveals about the structure of the graph. For every finite simple graph with \(m>0\) edges, we show that the sum of the two largest negative eigenvalue squares, with zero padding if necessary, is at most \((3+\sqrt{5})m/5\). Equality holds precisely for balanced complete blow-ups of the five-cycle, with isolated vertices allowed. We also prove a quantitative stability theorem: a graph close to equality can be transformed into such a blow-up, or the empty graph, by edge additions and deletions whose number, divided by \(m\), is bounded by a constant times the square root of the normalized spectral deficit. The exponent \(1/2\) is optimal. The proof proceeds through a sharp stability theorem for symmetric nonnegative matrices of arbitrary order. Its geometric component recovers five distinguished directions in a planar Gram representation, while a separate rounding theorem converts weighted matrix approximations into ordinary graphs. The rounding theorem applies to any fixed connected graph template with an edge. The matrix result also extends to symmetric nonnegative Hilbert–Schmidt kernels.

Retain the existing keywords and mathematical subject classifications unless the current journal requirements or the final paper's emphasis justify an adjustment. The wording of the edit bound incorporates the final precision instruction in R1-P2-093: additions as well as deletions are counted and normalized by the original edge count.

## R1-P1-003 — Rebuild the introduction around the problem

Page 2, opening paragraph: replace the paragraph beginning “The adjacency matrix records which pairs of vertices in a graph are joined by an edge.”

The current opening is accessible but moves too quickly from the basic identity to the answer. Give the reader a reason to care about the extremal question first.

Proposed replacement:

> A central question in spectral graph theory is how much the eigenvalues of a graph reveal about its structure. Some spectral quantities provide information about global properties of the graph, while others describe particular structural features. Here we investigate how much can be recovered from only two adjacency eigenvalues.
>
> Let \(G\) be a finite simple graph with \(m\) edges. The sum of the squared adjacency eigenvalues of \(G\) equals \(2m\). Although this identity fixes the total, it does not describe how that total is distributed among the individual eigenvalues. We ask how large a fraction can be carried by the two most negative eigenvalues.
>
> There are two natural aspects of this question. The first is extremal: determine the largest possible fraction and characterize the graphs that attain it. The second is structural: if a graph nearly attains this fraction, must it resemble an extremal graph? The latter question asks whether information from just two eigenvalues can identify a global combinatorial pattern.

This opening establishes the research problem independently of its eventual answer.

Page 2, paragraph beginning “Graph square energies usually sum”: move this literature context immediately after the preceding motivation.

Replace with:

> The distribution of the squared adjacency spectrum between its positive and negative parts has been studied through the positive and negative square energies of graphs [1, 9]. These quantities include all eigenvalues of the corresponding sign. Our question is different: we retain only the two negative eigenvalues of largest magnitude, without restricting the number of remaining negative eigenvalues. We seek a sharp bound that holds independently of the number of vertices.

This makes the distinction between the established research area and the present problem precise.

## R1-P1-004 — Introduce the historical benchmark before the main theorem

Move the relevant portion of the present “The matrix mechanism” discussion, currently on page 4, into the early introduction.

In particular, bring forward the comparison between one negative eigenvalue and two, the five-cycle example, and its history.

Proposed connecting prose:

> The case of a single negative eigenvalue offers a useful starting point. By the Perron–Frobenius theorem, the magnitude of any negative eigenvalue of a symmetric nonnegative matrix is bounded by its largest eigenvalue. Consequently, one negative eigenvalue can account for at most half of the squared spectrum.
>
> The situation changes when two negative eigenvalues are considered. The five-cycle provides a natural example.

Insert the existing five-cycle eigenvalue display here, preserving it exactly.

Then write:

> The two negative eigenvalues of the five-cycle account for the fraction
>
> \[
> \kappa=\frac{3+\sqrt{5}}{10}
> \]
>
> of its squared spectrum. This example appeared in the work of Goldberg and Shaked-Monderer [10, Example 2.8] on angles between matrix cones. Zhang [11, Section 3] subsequently determined the corresponding extremal cone angle for matrices of order five.
>
> Our results show that the same constant governs the selected two-negative-eigenvalue problem in arbitrary order. Moreover, we identify every equality case and show that near equality forces an approximation to the extremal structure.

Attribution safeguard: Zhang's paper addresses the angle between the two cones in order five; Goldberg and Shaked-Monderer explicitly discuss the five-cycle example. Preserve that distinction rather than describing their results as if they were already the same arbitrary-order graph stability problem.

Primary references:
- Goldberg and Shaked-Monderer: https://doi.org/10.13001/1081-3810.2842
- Zhang: https://doi.org/10.13001/ela.2021.6647

This historical comparison is essential. It gives the reader a concrete understanding of how the present result advances an existing mathematical problem.

## R1-P1-005 — Introduce blow-ups intuitively before formal notation

On page 2, immediately before the formal definition of a complete blow-up, introduce the following explanation:

> The extremal structure is obtained from the five-cycle by replacing each of its vertices with an independent set. Whenever two vertices of the original cycle are adjacent, we join every vertex in one corresponding set to every vertex in the other. The resulting graph is called a complete five-cycle blow-up. We call it balanced when the five sets have the same size.

Retain the formal definition and Figure 1. Avoid defining the same object twice in essentially identical language.

Move Figure 1 close to this explanation if the journal's layout permits.

Revised figure caption:

> A five-cycle and its balanced complete blow-up with two vertices in each class. Edges occur precisely between consecutive classes, and each such pair of classes induces a complete bipartite graph.

The illustration is an important strength of the current manuscript. Preserve it.

## R1-P1-006 — Make the main notation immediately interpretable

Page 2, paragraph beginning “For a real symmetric matrix \(A\)”.

Before defining \(\nu_1,\nu_2\), write:

> Since some graphs have fewer than two negative eigenvalues, it is convenient to use zero padding in the definition of the quantity we maximize.

Retain the existing definitions of \(\nu_1,\nu_2,s_2^-\) and \(\kappa\).

Immediately afterwards, state:

> For an adjacency matrix, the ratio \(s_2^-(G)/(2m)\) is therefore the fraction of the total squared spectrum carried by the two selected negative eigenvalues.

Introduce the entrywise nonnegativity versus positive semidefiniteness notation where it becomes necessary for the matrix result. It need not interrupt the initial graph discussion.

## R1-P1-007 — Preserve Theorem 1.1 and explain its significance

Retain Theorem 1.1 and equations (1.1)–(1.2) without mathematical alteration.

Replace the two explanatory paragraphs immediately following the theorem with:

> The theorem gives more than an upper bound on two eigenvalues. It identifies a specific global graph structure from an extremal spectral condition. The equality statement determines exactly when that condition holds, while the stability statement describes what remains true when it holds only approximately.
>
> The normalization in the stability estimate is important. The number of edge changes is measured relative to the original number of edges, rather than to the square of the number of vertices. No minimum-degree or density assumption is required. The empty graph is included among the permitted targets, and the numerical constant in the estimate is not optimized.
>
> The square-root dependence on the deficit is unavoidable. In Section 6, we construct unbalanced five-cycle blow-ups for which the spectral deficit is of quadratic order in the relative class-size imbalance, whereas the required proportion of edge changes is of linear order.

Important: Do not suggest that the large explicit edit constant produces useful numerical estimates for every moderately small deficit. The result's strength is its order-independent asymptotic control and optimal exponent.

## R1-P1-008 — Explain why a matrix theorem is necessary

Pages 3–4, heading “The matrix mechanism”.

Replace the heading with: **The underlying matrix problem**

Replace the opening paragraph with:

> Although Theorem 1.1 is a statement about ordinary graphs, it is useful to work first with a larger class of matrices. An adjacency matrix has entries in \(\{0,1\}\), but allowing arbitrary nonnegative entries gives access to a geometric formulation of the spectral problem. The graph theorem then follows by recovering the additional information supplied by the binary entries.

Retain the Frobenius-norm identity.

After the display, add:

> In this formulation, the squared eigenvalues describe how the squared Frobenius norm is distributed among the spectral modes. The same extremal question can therefore be asked for every real symmetric nonnegative matrix, not only for adjacency matrices.

Do not repeat the earlier five-cycle spectrum calculation after it has been moved forward.

## R1-P1-009 — Explain the matrix equality family before its formula

Page 4, immediately before (1.3).

Replace the introduction to \(\mathcal H_5(n)\) with:

> The matrix analogue of a balanced five-cycle blow-up must allow weights to vary within each of the five classes. The classes remain disjoint, and the nonzero blocks occur only between consecutive classes, but those blocks need not be binary.
>
> This leads to the following family.

Retain equation (1.3).

After the display, write:

> Each column of \(U\) specifies the weights belonging to one class. Nonnegativity and orthogonality force the column supports to be disjoint. The factor \(C_5\) prescribes which pairs of classes interact, while \(t\) sets the common scale.
>
> Thus the nonzero blocks have rank one, and the five-cycle pattern is retained even though the individual entries within those blocks may vary. Zero rows correspond to unused indices.

Preserve the existing statement covering \(n<5\).

This explanation is necessary because the expression \(tUC_5U^T\) is considerably more abstract than the graph illustration.

## R1-P1-010 — Strengthen the interpretation of Theorem 1.2

Keep the theorem and its two inequalities unchanged.

Replace the discussion after Theorem 1.2 with:

> The matrix theorem is not restricted to a prescribed dimension or rank. It identifies the exact extremal family and gives quantitative control of the distance to that family in the Frobenius norm. The optimal exponent remains \(1/2\), even when the matrices have order five.
>
> Theorem 1.2 immediately supplies the graph inequality, because the squared Frobenius norm of an adjacency matrix is twice its number of edges. Obtaining graph stability, however, requires another argument. A matrix that is close to an adjacency matrix in Frobenius norm need not itself describe a graph.

Retain the observation concerning three negative modes, but place it in the concluding scope paragraph or leave it to Section 7.3 rather than interrupting the explanation of the graph theorem.

## R1-P1-011 — Sell the independent value of the rounding theorem

Pages 4–5.

Replace the paragraph beginning “The rounding step works for any fixed connected graph \(F\)” with:

> The difficulty is that the matrix theorem produces weighted classes, whereas the conclusion of Theorem 1.1 requires ordinary vertex classes of equal size. Converting one structure into the other is a separate problem: the factor weights must be made compatible across all the nonzero blocks, and the resulting class sizes must be converted into actual numbers of vertices.
>
> We address this problem in a more general setting. Suppose that an adjacency matrix is close to a weighted blow-up of a fixed connected graph \(F\). Theorem 5.1 shows that this approximation can be converted into a complete \(F\)-blow-up, with a quantitative bound on the number of edge changes.

Retain the displayed estimate from the original introduction.

Then replace the bipartite/non-bipartite discussion with:

> The structure of \(F\) determines the allowed class sizes. When \(F\) contains an odd cycle, all classes in the resulting blow-up have the same size. When \(F\) is bipartite, the sizes need only agree separately on the two sides of its bipartition. The complete bipartite graphs \(K_{a,b}\), with \(F=K_2\), illustrate why the latter freedom is necessary.
>
> This rounding theorem is independent of the spectral inequality. It applies whenever an appropriate weighted approximation is available.

Keep the existing qualification that the theorem does not give an algorithm for finding the best approximation. Preserve the permitted empty target and all hypotheses.

This is one of the manuscript's main opportunities to demonstrate methodological breadth. Present the rounding theorem as a reusable mathematical result, not merely a technical operation needed to finish Theorem 1.1.

## R1-P1-012 — Rewrite “Relation to earlier work”

Pages 5–6. Reorganize the existing literature discussion into four connected paragraphs. Avoid repeating the history of the five-cycle already introduced earlier.

### Paragraph 1: Spectral duality and the new contribution

> Goldberg and Shaked-Monderer [10] developed a geometric approach relating the negative eigenvalues of nonnegative matrices to entrywise negative parts of positive semidefinite matrices. We use the rank-constrained form of this duality. For two selected negative eigenvalues, the auxiliary positive semidefinite matrix has rank at most two, so the problem admits a planar Gram representation.
>
> The additional difficulty in obtaining stability is that a sharp inequality alone does not control how a nearly extremal matrix is assembled. We therefore recover both the directions of the planar Gram factors and their aggregate squared lengths. These estimates lead to the matrix stability theorem, after which the separate graph-rounding argument yields the edge-edit result.

This clearly distinguishes the established tool from the manuscript's claimed new work.

### Paragraph 2: Relation to square-energy and intermediate-eigenvalue problems

> The present problem also differs from bounds for the full positive and negative square energies. For example, Elphick et al. [9, Theorem 19] study a lower bound under assumptions on the number of negative eigenvalues and the minimum degree. Here we bound the contribution of two selected negative eigenvalues from above, without restricting the remaining negative spectrum or imposing a minimum-degree condition.

Retain the relevant recent preprint discussion, but shorten it. Explain what separates the problems rather than listing titles without a clear narrative purpose.

Do not claim that the present paper settles the full square-energy conjecture or the general intermediate-eigenvalue problem.

### Paragraph 3: Relation to polynomial energy bounds

> The planar formulation places the problem within the general framework of polynomial bounds for spherical codes and energy optimization [7, 8]. Bounds for weighted configurations and constraints on harmonic moments are also relevant [4]. In our setting, however, the second moment is not prescribed: it must itself be controlled by the spectral deficit.
>
> The polynomial used below is designed to provide both pieces of information. Its contact points identify the regular pentagon, and its coefficient inequalities control the harmonic moments needed to recover the weights on the five directions.

Retain the Glazyrin citation and its precise role if the source supports the existing comparison. Avoid unnecessary novelty claims about linear-programming or polynomial-bound methods themselves.

### Paragraph 4: Relation to nonnegative matrix rounding

> Rounding a nonnegative rank-one approximation to a binary matrix has been studied previously [5], as have perturbation questions for orthogonal nonnegative factorizations [6]. In a graph-template approximation, the same factor is used in several incident blocks. Consequently, the scales cannot be chosen independently for each block.
>
> Our rounding argument controls these shared scales through the signless Laplacian of the template. This explains why the appropriate class-size constraints differ between bipartite and non-bipartite graphs.

Preserve the distinction between prior rank-one rounding and the simultaneous compatibility problem.

## R1-P1-013 — Clarify the companion manuscript's relationship

Page 6, paragraph beginning “A companion manuscript by the author”.

Replace with:

> A companion manuscript, Selected negative square energy: sharp asymptotics and Gram geometry, considers the regime in which the number of selected negative eigenvalues grows. It shares the variational formulation and the general approach of transferring geometric deficit estimates to spectral stability. The present paper concerns the fixed two-mode problem, for which we obtain an exact sharp constant, a complete equality classification and an optimal-exponent graph edit estimate.

Confirm the companion manuscript's bibliographic status and describe it accurately. Do not present an unpublished companion manuscript as independently established published literature.

## R1-P1-014 — Replace the proof roadmap

Page 6, under “Proof organization”.

Use this replacement:

> The proof consists of three principal steps.
>
> First, we reformulate the problem in terms of a positive semidefinite matrix of rank at most two. Such a matrix is a Gram matrix of planar vectors. This reformulation, developed in Section 2, separates the spectral question from the geometric one.
>
> Second, we study the directions and lengths of these vectors. Section 3 shows that near equality concentrates the directions near a regular pentagon and controls the total squared length associated with each of its five rays. Section 4 converts this information into a Frobenius-norm approximation and proves the matrix stability theorem.
>
> Finally, we return to ordinary graphs. Section 5 shows how the binary entries of an adjacency matrix permit a weighted graph-template approximation to be rounded to an actual blow-up. Section 6 combines the estimates and establishes the optimality of the graph stability exponent.
>
> Section 7 gives related consequences for circle measures, planar tight frames and nonnegative matrix spectra, and explains the limitations of the two-mode result.

The roadmap should allow a reader to understand the architecture before encountering the technical sections.

# PART IV — COMPLETE TECHNICAL EXPOSITION OVERHAUL

The technical revision must make each proof answer three questions for the reader:

1. What are we trying to establish at this stage?
2. Why is the next mathematical object useful?
3. What information does the calculation provide for the following stage?

Do not add these questions literally to the manuscript. They are editorial principles for organizing the proofs.

All references to equations below use the numbering in the November 26 manuscript. If production changes numbering, update every cross-reference consistently.

## Section 2 — From Gram matrices to negative eigenvalues

Current difficulty: The variational formulation is introduced before the reader has a sufficiently intuitive understanding of why an auxiliary positive semidefinite matrix is useful. The proof of Lemma 2.1 also introduces several quantities simultaneously.

### R1-P1-015 — Section opening, page 6

Replace the opening with:

> We begin by separating the spectral problem from the geometric problem that lies behind it.
>
> To study the negative eigenvalues of a symmetric matrix, we introduce a positive semidefinite test matrix supported on the corresponding eigenspaces. Restricting its rank allows us to retain only a prescribed number of negative eigenvalues. In particular, the two-eigenvalue problem leads to a test matrix of rank at most two.
>
> Such a matrix can be represented as the Gram matrix of vectors in a plane. The spectral optimization can therefore be expressed in terms of the inner products of planar vectors.

Then explain that the reduction is stated for arbitrary \(r\) because the variational step itself is not specific to two eigenvalues.

### R1-P1-016 — Entrywise positive and negative parts

Before introducing \(P_-\) and \(P_+\), add:

> The sign of an individual entry of a positive semidefinite matrix need not be positive. It is these entrywise signs, rather than the signs of the eigenvalues of the test matrix, that will be relevant to the geometric problem.

Retain the precise definitions.

Keep the explicit warning that entrywise negative parts are not spectral negative parts. This distinction is essential to understanding the paper.

### R1-P1-017 — Equation (2.1)

Do not introduce the variational identity without an explanation of its role.

Immediately before it, write:

> The following identity expresses the selected negative square energy as an optimization over low-rank positive semidefinite test matrices.

Break the existing explanation after (2.1) into three short paragraphs:

Compression:

> Fix the range of the test matrix \(P\). Compressing \(A\) to this subspace reduces the optimization to the corresponding symmetric compression.

Optimization on the subspace:

> After diagonalizing the compression, optimization over positive semidefinite test matrices of Frobenius norm at most one gives the Euclidean norm of its negative eigenvalues. The minimum principle relates these eigenvalues to the selected negative eigenvalues of \(A\).

Attainment:

> The bound is attained by choosing the test matrix from the selected negative eigenspaces of \(A\), with the magnitudes of those eigenvalues as coefficients, and normalizing its Frobenius norm.

Preserve all details of the original argument, including the case of no negative eigenvalues.

### R1-P1-018 — Passage from (2.1) to (2.2), pages 6–7

Before presenting the equivalence of the two best constants, add:

> The advantage of this formulation becomes apparent when \(A\) is entrywise nonnegative. A negative inner product with \(P\) is then governed by the negative entries of \(P\). We can consequently replace an optimization over nonnegative matrices by an optimization over low-rank positive semidefinite matrices.

Retain the supremum argument and attribution to [10].

Conclude with:

> Thus the spectral inequality reduces to a bound on the proportion of the squared Frobenius norm of a low-rank Gram matrix carried by its negative entries.

This sentence should be the conceptual transition into the main geometric problem.

### R1-P1-019 — Lemma 2.1, motivation

Replace the brief introduction to Lemma 2.1 with:

> The equality of the two optimal constants is enough for the extremal inequality, but not for stability. For the latter, we need to know that an almost extremal Gram matrix leads to a nearby structured nonnegative matrix.
>
> The following lemma provides this transfer. It assumes that a geometric argument has already identified the structure of nearly extremal Gram matrices and converts that information into a Frobenius-norm estimate for the original matrix.

Do not change the lemma statement.

### R1-P1-020 — Lemma 2.1, complete proof restructuring

Break the proof into the following meaningful stages, using short paragraph headings or ordinary opening sentences.

| Original location | Required replacement or insertion |
|---|---|
| Opening of proof | “Choose the positive semidefinite test matrix formed from the selected negative spectral modes of \(A\). This choice retains exactly the spectral information that appears in the deficit.” |
| Definitions of \(s,a,N,R,e,q\) | Introduce the notation in two groups. First give the quantities describing the spectral test matrix and the original norm. Then introduce its entrywise positive and negative parts and their contributions to the inner product. |
| Before (2.4) | “The first step is to relate the spectral quantity to the entrywise negative part of the chosen test matrix.” |
| After (2.4) | “These estimates give the sharp spectral bound. More importantly for the present lemma, they provide two quantitative comparisons when the deficit is small.” |
| Before (2.5) | “First, the original matrix is close to the appropriately rescaled negative part of the test matrix.” |
| Before (2.6) | “Second, the test matrix is itself close to attaining the geometric inequality.” |
| After (2.6) | “The assumed geometric stability estimate may therefore be applied to the same test matrix.” |
| Final contraction argument | “Taking entrywise negative parts cannot increase the Frobenius distance. We can now combine the geometric approximation with (2.5) to obtain the desired approximation of \(A\).” |

Retain every existing calculation and the cases \(s=0\) and \(a=0\).

The reader should finish the lemma understanding that it performs a deficit-to-distance transfer, rather than seeing only a sequence of norm manipulations.

### R1-P2-021 — Hilbert–Schmidt extension at the end of Section 2

Keep this extension, but introduce it with:

> The argument uses only the selected finite-dimensional spectral subspace. It therefore has a direct analogue for compact self-adjoint operators defined by Hilbert–Schmidt kernels.

Retain the precise assumptions and explanation of how the inner products and entrywise parts are interpreted. Do not require the graph-theory reader to master the infinite-dimensional setting before proceeding to Section 3.

## Section 3 — A planar energy bound and recovery of directions

This is the mathematical heart of the paper. Its exposition should receive special attention.

The current section proceeds relatively quickly from planar vectors to measures, Fourier moments and a degree-eight polynomial. The reader needs a clearer explanation of the geometric problem before being presented with its technical solution.

### R1-P1-022 — Section 3 opening, page 8

Replace the opening with:

> A positive semidefinite matrix of rank at most two is the Gram matrix of a collection of planar vectors. Its entries are the inner products between those vectors.
>
> Whether an inner product is positive or negative depends on the angle between the corresponding directions, while its magnitude also depends on their lengths. It is therefore natural to separate the directional information from the lengths.
>
> We do this by assigning mass to each direction in proportion to the squared lengths of the vectors pointing in that direction. The resulting probability measure on the circle records the information needed for the Gram-matrix problem.
>
> Our first objective is to determine which directional distribution maximizes the contribution of negative inner products. We then study what can be said about a distribution that nearly attains the maximum.

This gives a natural reason for the probability-measure formulation.

### R1-P1-023 — Introduce the circle quantities by their meaning

Before the definitions of \(m_k,S(\mu),I(\mu)\), explain:

> We use the usual angular distance on the circle. The interaction between two directions is given by the cosine of their angular difference. We are interested both in the total squared interaction and in the part coming from negative inner products.

Retain the definitions.

Immediately after them, insert:

> The quantity \(S(\mu)\) measures the total squared interaction, while \(I(\mu)\) measures only the contribution from pairs with negative inner product. The moments \(m_k\) are the complex Fourier moments of the directional distribution.
>
> The relevant extremal problem is to maximize the ratio of the negative interaction to the total interaction, rather than simply maximize \(I(\mu)\) alone.

Use the existing notation consistently. Do not introduce new quantities unless they are merely explanatory labels for existing ones.

### R1-P1-024 — Explain why isotropy is discussed

Replace the paragraph beginning “If \(\mu\) is isotropic” with:

> The second Fourier moment has a special role because it determines the total squared interaction through the identity above. For an isotropic measure, the second-moment matrix is a scalar multiple of the identity, and \(m_2=0\).
>
> We do not assume isotropy in the matrix problem. We must therefore prove a relative energy bound that remains valid when the second moment is nonzero. A successful stability estimate must also explain why this moment becomes small near equality.

Retain the precise isotropy definition, identity for \(S\), and statement that isotropy does not require \(m_1=0\).

## Section 3.1 — The polynomial bound

### R1-P1-025 — Explain the polynomial method before giving coefficients

Replace the opening of Section 3.1 with:

> To bound the negative interaction, we construct a polynomial that lies above the function \(f(z)=(-z)_+^2\) on \([-1,1]\).
>
> The reason for using a polynomial is that its expansion in Chebyshev polynomials can be integrated explicitly against the directional distribution. The resulting terms are expressed in the Fourier moments of the measure, whose squared magnitudes are nonnegative.

Introduce the Chebyshev polynomials and retain (3.1).

After (3.1), add:

> This turns the energy estimate into a problem of choosing a polynomial with suitable coefficients and suitable points of contact with \(f\).

### R1-P1-026 — Explain why the pentagon determines the contact points

Before the existing discussion of the contact conditions, write:

> The equality candidate suggests how the polynomial should be constructed. If the directions lie at the vertices of a regular pentagon, only three inner products occur among them. A sharp polynomial bound should agree with the interaction function at these values.

Retain the three contact values and the discussion of tangency.

After the factorization involving \(1-T_5(z)\), insert:

> This factor vanishes at the required contact points, with the appropriate multiplicities. It therefore provides freedom to adjust the polynomial coefficients without losing the contacts that are needed for equality.

Do not invent a historical account of how the degree-eight certificate was discovered. Explain its mathematical design and its role using the existing construction.

### R1-P1-027 — Motivate the second-moment coefficient

Before (3.2)–(3.3), write:

> We require slightly more than the coefficient signs needed for an ordinary polynomial energy bound. Since isotropy is not assumed, the coefficient of the second harmonic must leave a positive margin in the relative inequality. This margin will later control the second Fourier moment of a nearly extremal measure.

Retain the coefficients \(a_k,D,c_*,h,b\), their values and all formulas exactly.

Do not introduce the entire list of constants without explaining the purpose of the polynomial first.

### R1-P1-028 — Lemma 3.1: make its two objectives explicit

Before the statement, add:

> The next lemma records the two properties of the polynomial that we need. First, it gives a sharp pointwise majorant with the prescribed equality points. Second, it gives a quantitative lower bound on the gap away from those points. The second property is what makes directional stability possible.

Keep the statement unchanged.

### R1-P1-029 — Lemma 3.1: reorganize the proof

Pages 9–10. The proof should have two clearly separated parts.

Part A: Pointwise majorization and exact contact points.

Introduce the two branches of the interaction function before presenting the factorizations.

> Since the interaction function vanishes on the nonnegative half of the interval and equals \(z^2\) on the negative half, we treat these two intervals separately.

Retain (3.5), (3.6) and the Bernstein polynomial definitions.

Immediately before the table, explain:

> The Bernstein representation is convenient because the basis polynomials are nonnegative and sum to one on their defining interval. Lower bounds on the coefficients consequently give lower bounds on the corresponding polynomial.

Position Table 1 as close as possible to (3.6), ideally before the paragraph that applies its coefficient bounds.

Retain the recurrence and existing details needed to reproduce the expansions. Do not replace the coefficient table with an unsupported statement that a calculation was performed.

Part B: Quantitative separation from the pentagon angles.

Before introducing \(\alpha,\beta\), write:

> Knowing the exact contact points is sufficient for identifying equality cases. For stability, however, we need to know how rapidly the polynomial gap increases as the angle moves away from one of these contacts.

Then retain the angular analysis, but separate it into the intervals already present in the proof.

Add descriptive transitions:

| Existing interval | Introductory sentence |
|---|---|
| \(0\leq\psi\leq\alpha/2\) | “In this interval, the relevant contact is the direction corresponding to zero angular difference.” |
| \(\alpha/2\leq\psi\leq\pi/2\) | “We now use the contact at the first nonzero pentagon angle.” |
| \(\pi/2\leq\psi\leq\pi\) | “On the negative-cosine branch, the second factorization provides the required control.” |

Preserve all sine estimates and numerical bounds.

End the proof with:

> Together, these estimates show that the gap controls the squared angular distance from the set of pentagon differences.

The calculation remains fully reproducible, but the reader can now understand what each interval is doing.

## Section 3.2 — The full deficit

### R1-P1-030 — Explain the deficit decomposition

Page 10. Replace the opening with:

> The polynomial bound gives more than the energy inequality. After integration, the difference between the upper bound and the observed energy separates into several nonnegative terms. These terms measure different departures from the extremal configuration.
>
> One measures how far pairwise angular differences are from the pentagon differences. The others measure the sizes of particular Fourier moments. The positive coefficient of the second moment is especially important because isotropy was not imposed in advance.

Keep Proposition 3.2 and (3.7).

Immediately after (3.7), explain:

> The identity is the principal source of quantitative information in the geometric argument.

### R1-P1-031 — Proposition 3.2, equality classification

Divide the existing equality proof into two conceptual steps.

Step 1: Recover the possible locations.

> If the deficit vanishes, then the angular gap vanishes on the support of the measure. Fixing one direction in the support consequently restricts all other directions to the same rotated pentagon.

Retain the existing continuity and support-neighborhood argument.

Step 2: Recover the masses.

> The preceding step restricts the locations but does not determine the masses placed at them. The vanishing Fourier moments supply the missing information.

Then retain the discrete Fourier inversion argument, including the treatment of initially zero masses and the converse equality calculation.

This two-step distinction is central to the paper. Do not bury it in one dense paragraph.

## Section 3.3 — One rotation controls both locations and masses

### R1-P1-032 — Improve the motivation for quantitative recovery

Page 11. Replace the opening with:

> We now seek the quantitative analogue of the equality argument. There are two separate tasks: locating the support near a single rotated pentagon and showing that the total mass near each of its vertices is close to one fifth.
>
> The angular-gap estimate addresses only the first task. A measure supported on the vertices of a regular pentagon can have an arbitrary distribution of masses while its pairwise angular gap remains zero. We therefore also need the Fourier-moment terms in the deficit decomposition.

Retain the constants in (3.8).

Introduce them as constants collecting the estimates from the angular gap and the first two Fourier moments, not as unexplained numerical expressions.

### R1-P1-033 — Lemma 3.3, explain the projection

Before the proof, add:

> The same rotation must be used for both conclusions. Otherwise, separate approximations of the directions and the masses would not provide the coherent five-class structure needed in the matrix application.

Keep all three estimates in the lemma.

Restructure its proof as follows:

| Proof location | Required explanation |
|---|---|
| Definition of \(F(\phi)\) | “For each possible initial angle, measure the average squared distance to the corresponding rotated pentagon.” |
| Averaging argument | “Averaging over the original measure allows us to choose a rotation whose total projection cost is controlled by the deficit.” |
| Choice of minimum | Retain explicitly that the chosen angle need not be an atom. |
| Nearest-vertex projection | “Assign each direction to a nearest vertex of the selected pentagon. The resulting projected measure has five masses.” Preserve measurability and tie-breaking details. |
| Definition of \(\nu=T_\#\mu\) | Explain that this means moving the mass at each direction to its selected pentagon vertex. |
| Fourier estimates | “Moving the directions changes their Fourier moments by an amount controlled by the same projection cost.” |
| Fourier inversion and Parseval | “Once the directions lie on a fixed regular pentagon, the remaining problem is finite-dimensional: recover its five real masses from their discrete Fourier coefficients.” |

Retain (3.9)–(3.11), the Lipschitz estimates and the complete calculation.

Conclude with:

> The lemma gives a single pentagon for which both the angular error and the deviations of the five masses are controlled by the original deficit.

This is the precise information that Section 4 needs.

## Section 4 — Recovery of Gram factors and matrix stability

### R1-P1-034 — Rewrite the section opening, page 12

The transition from geometric localization to matrix approximation is one of the paper's most interesting ideas. Explain it before entering the functional-analytic notation.

Use:

> The preceding section controls a probability measure describing the directions of the Gram factors. To recover a nearby Gram matrix, we must return to the vectors themselves.
>
> There are two operations to perform. First, we move each vector onto one of the five selected rays without changing its length. Second, we rescale the vectors on each ray so that the total squared length is the same on all five rays.
>
> The second operation is possible because the preceding mass estimate controls the aggregate squared length associated with each ray. No lower bound on the length of an individual vector is needed.

This explains the mathematical strategy much more naturally.

### R1-P1-035 — Explain the use of kernel notation

Replace the paragraph beginning “In the matrix case, the integrals below are finite sums” with:

> For matrices, the following argument concerns a finite collection of planar vectors, one for each matrix index. The same proof works for finite-rank Hilbert–Schmidt kernels. We therefore use integral notation, with the matrix case obtained by taking counting measure.

This is important because the main intended audience is graph theorists. They should know they can interpret the integrals as finite sums.

### R1-P1-036 — Lemma 4.1, introductory notation

Keep the lemma statement unchanged.

At the beginning of its proof, before introducing \(T_0\), explain:

> The quantity that determines the weight of each direction is the squared length of its Gram factor. We first collect these lengths into a probability measure, allowing us to apply the results of Section 3.

After defining \(T_0\), write:

> Thus \(T_0\) is the total squared length of the Gram factors, and dividing by \(T_0\) gives the normalization needed for the directional probability measure.

Preserve the statements concerning the finite-rank factorization, the zero case and the absence of a required diagonal representative of the kernel.

Before (4.2), insert:

> The separation between directions and lengths now gives the following identities connecting the matrix deficit with the directional deficit.

### R1-P1-037 — Lemma 4.1, separate the large-deficit case

The proof currently proceeds rapidly from (4.2) to the large-deficit threshold.

Replace that transition with:

> We first dispose of the case in which the deficit is sufficiently large. In this case, the permitted zero approximation already satisfies the required estimate. The remaining case is the one in which we must recover a nonzero pentagonal structure.

Retain the threshold and all bounds exactly.

### R1-P1-038 — Lemma 4.1, restructure factor recovery into three stages

Pages 12–13. Use the following prose before each stage.

Stage 1: Align the directions.

> Lemma 3.3 supplies five rays and a nearest-ray assignment. Move each nonzero Gram factor to its assigned ray, preserving its length. The cost of this operation is controlled by the angular projection estimate.

Retain the definitions of the cells and \(y(x)\), followed by (4.3).

Stage 2: Equalize the aggregate squared lengths.

> After moving the directions, the total squared length on each ray need not be exactly the same. The mass estimate controls this remaining imbalance. We therefore multiply every vector on a given ray by the same scaling factor, chosen to make its total squared length equal to one fifth of the overall total.

Retain the definition of \(z_*\) and (4.4).

Add:

> The rescaling depends only on the aggregate mass of a ray, not on the smallest individual vector length.

Stage 3: Return to the Gram matrix.

> We have now constructed a nearby family of planar factors with the required directions and aggregate lengths. It remains to translate the distance between the factors into a distance between their Gram matrices.

Retain the Gram-kernel expansion and the final estimate.

The proof should read as a construction that the reader can reproduce, not merely as a chain of inequalities.

### R1-P1-039 — Proof of Theorem 1.2

Page 13. After applying Lemma 2.1, insert:

> We now identify the structure of the nonnegative matrix obtained from the recovered Gram factors. This is the point at which the regular pentagon becomes a five-cycle matrix.

Retain the definition of the five nonnegative functions \(f_j\).

Before identifying the negative inner products, write:

> The five rays prescribe the possible signs of the inner products. Taking the entrywise negative part keeps precisely the interactions between the appropriate pairs of rays.

After the existing relabelling explanation, add:

> These pairs form a five-cycle. The magnitudes of the retained interactions are incorporated into the common scale, and the individual factor lengths give the nonnegative column weights.

Retain the exact representation and formula for \(t\).

Consider including a small mathematical diagram showing the five Gram directions and the pairs associated with negative inner products, provided that it adds explanatory value and is consistent with the existing relabelling. This would be an exposition figure, not a new mathematical result.

### R1-P2-040 — Move numerical bookkeeping to the end of the conceptual argument

Keep (4.5) and all rational bounds.

Introduce the numerical estimates with:

> To obtain the explicit constant in Theorem 1.2, we now collect the constants from the geometric estimate and the transfer lemma.

Keep these calculations together. They should not interrupt the reader's understanding of the recovered equality family.

### R1-P1-041 — Clarify the equality proof

Retain both directions of the equality classification, but separate them into distinct paragraphs.

> At zero deficit, the stability estimate gives an exact representation in the proposed equality family. This establishes the necessity of that structure.
>
> Conversely, every nonzero matrix in the family has the five-cycle spectral structure, up to its common scale. The five-cycle calculation in the introduction therefore gives equality.

Retain the original argument concerning the nonzero eigenvalues and the zero alternative.

## Theorem 4.2 — Infinite-dimensional extension

### R1-P2-042 — Improve placement and motivation

Page 14. Use:

> The same factor-recovery argument applies to symmetric nonnegative Hilbert–Schmidt kernels. In the infinite-dimensional setting, the five nonnegative column vectors are replaced by five nonnegative functions with disjoint supports.

Keep the full theorem, including the standard sigma-finite assumption, the almost-everywhere qualifications, the precise equality family and all constants.

After (4.6), add:

> The disjoint supports play the same role as the five disjoint classes of indices in the matrix theorem.

Do not present the infinite-dimensional extension as a separate conceptual breakthrough unless the literature positioning supports that claim. Its value here is the breadth of the geometric formulation.

## Section 4.1 — The matrix exponent

### R1-P1-043 — Motivate the sharpness example

Replace the opening with:

> The stability theorem bounds the distance to the equality family by the square root of the deficit. To show that this exponent is optimal, we need perturbations for which the deficit decreases quadratically while the distance to the equality family decreases only linearly.
>
> Such perturbations can already be constructed in order five by changing the weights on two cycle edges.

Retain the definition of \(J\) and \(A_\varepsilon\).

Before (4.7), explain:

> We use the spectral test matrix of the unperturbed five-cycle to control the deficit of the perturbed matrix.

Before the discussion of \(\mathcal H_5(5)\), write:

> We must also control the actual distance to the entire equality family, not merely the distance to the particular five-cycle matrix from which the perturbation was constructed.

Retain the proof concerning permutation matrices, finitely many cycle supports, sufficiently small perturbations and normalization.

Finish with:

> The different orders of the deficit and the distance establish the optimality of the square-root exponent.

## Section 5 — Rounding a weighted graph template

This section needs the greatest improvement in technical readability after Section 3.

The rounding argument is potentially an independently valuable contribution, but the current exposition introduces the template, signless Laplacian, support probabilities, logarithmic variables and several error parameters in rapid succession.

The reader should first understand the rounding problem in ordinary graph-theoretic language, then learn the algebraic machinery needed to solve it.

### R1-P1-044 — Rewrite the section opening, page 15

Use:

> We now return to ordinary graphs. The matrix stability theorem gives an approximation with a prescribed pattern of nonzero blocks, but the entries within those blocks may have different weights. A graph adjacency matrix, by contrast, has entries equal to zero or one.
>
> The problem is to recover actual vertex classes from the weighted factors. Because a single factor can occur in several incident blocks, the rounding cannot be carried out independently on each block.
>
> This issue is not specific to the five-cycle. We formulate and solve the rounding problem for an arbitrary fixed connected graph template.

### R1-P1-045 — Introduce the template and target family naturally

Retain all existing parameters \(k,q,d,A_F,Q_F,\lambda_+(F)\), but stagger their introduction.

Begin with the graph \(F\), its vertices and edges, and the meaning of a complete \(F\)-blow-up.

Introduce the target family \(\mathcal B_F(n)\) and its class-size requirements next.

Explain:

> The target graphs retain the adjacency pattern of \(F\). The additional restriction is that the class sizes must be compatible with a single normalized weighted factorization.

Introduce the signless Laplacian when discussing how that compatibility is enforced. If all parameters are needed before Theorem 5.1, retain them there but explain their individual roles.

Avoid an uninterrupted catalogue of notation.

### R1-P1-046 — Move the constant-factor example before the theorem, or directly after it

The existing example on page 15 beginning “Suppose first that each column of \(U\) is constant” is extremely useful.

Expand its explanatory prose:

> Before proving the quantitative theorem, consider the simplest situation, in which the factors are already constant on their respective supports. Normalizing a factor then determines its value from the size of its support.
>
> The requirement that a nonzero block consist entirely of ones imposes a relation between the sizes of its two classes.

Retain the existing equation \(n_i n_j=t^2\).

Then explain:

> Along a path in the template, these relations require the class sizes to alternate. If an odd cycle is present, the alternating sizes must agree. In a bipartite template, two different sizes can persist on the two sides of the bipartition.

Retain the exact statement of Theorem 5.1.

This elementary discussion should be the reader's mental model for everything that follows.

### R1-P1-047 — Explain the signless Laplacian

Before introducing \(Q_F\) and logarithmic deviations in earnest, write:

> The class-size relations above are multiplicative. Taking logarithms turns them into additive relations between the quantities assigned to adjacent classes.
>
> The signless Laplacian is a natural operator for this purpose because it measures the edgewise sums of quantities assigned to the vertices of the template.

Preserve the definition \(Q_F=D_F+A_F\).

Explain the intended meaning of its smallest positive eigenvalue:

> Its smallest positive eigenvalue controls the quantitative passage from approximate edgewise compatibility to a nearby exactly compatible choice of class scales.

Do not use unexplained spectral terminology here. Its role is central, and this paragraph makes that role intuitive.

### R1-P1-048 — Introduce truncated logarithmic deviations

Replace the paragraph introducing \(\rho\) with:

> Taking logarithms is useful for studying multiplicative errors, but factors that are very small can have very large logarithms. We therefore do not attempt to control the ordinary squared logarithmic deviations.
>
> Instead, we use a bounded measure of logarithmic error.

Retain the definition of \(\rho\).

After the display, write:

> This quantity records small deviations accurately while preventing isolated very small factors from producing uncontrolled logarithmic costs. Its subadditivity is sufficient for the compatibility argument.

### R1-P1-049 — Replace the roadmap for the rounding proof

Use:

> The proof proceeds in three stages.
>
> First, we use the binary entries of the adjacency matrix to find a compatible scale for each class. Second, we retain the vertices whose factors are close to those scales and relate their number to the predicted class sizes. Third, we complete the required bipartite blocks and remove the excess vertices needed to make the class sizes exactly compatible.
>
> Each stage is quantitative, so the total number of edge additions and deletions can be bounded in terms of the original matrix approximation error.

## Section 5.1 — Binary error determines compatible scales

### R1-P1-050 — Explain the block errors

Page 16. Before (5.2), insert:

> Since the columns of \(U\) have disjoint supports, each column corresponds to a separate class of vertices. We first measure the approximation error on the blocks prescribed by the edges of the template.

Retain \(E_{ij}\) and \(\eta\).

After (5.2), add:

> Here \(E_{ij}\) is the squared approximation error on one template-edge block, and \(\eta\) collects these errors after normalization by the common scale.

Keep the distinction between the total Frobenius error and the error counted over unordered template edges explicit.

### R1-P1-051 — Motivate the probability weights and logarithmic variables

Before introducing the random variable \(Z_i\), write:

> We need to determine whether the factor values within each class concentrate near a common scale. Rather than sampling vertices uniformly, we weight them according to the squared factors. This is the weighting naturally associated with the normalized columns and with the squared matrix error.

Then introduce the existing logarithmic random variables.

Add:

> The logarithmic form allows products of factors in adjacent classes to be studied through sums of their logarithms.

Retain the independence assumptions.

### R1-P1-052 — Explain the objective of Lemma 5.2

Before the lemma statement, insert:

> The next lemma shows that small binary approximation error produces class scales that are not only individually representative but also compatible with one another across every template edge.

Keep all constants, assumptions and conclusions.

Explain the kernel of the edge-sum map before relying on it in the proof.

Ensure that the adjacency matrix \(A_F\) and the edge-sum operator are typographically distinguishable throughout. If the existing LaTeX already distinguishes them clearly, preserve that notation rather than introducing an unnecessary renaming.

### R1-P1-053 — Lemma 5.2, first part: convert binary error into logarithmic error

Before (5.4), write:

> We first need a scalar estimate that translates the error of approximating a zero or one by a positive number into a bounded logarithmic error.

Retain all three cases in the proof of (5.4).

Before (5.5), add:

> Apply this scalar estimate to the product of two factors belonging to adjacent classes. The squared-factor sampling weights allow the resulting expectation to be expressed in terms of the original block approximation error.

After (5.5):

> Thus small binary error forces the sum of the logarithmic factors from adjacent classes to be small in the truncated squared-distance sense.

### R1-P1-054 — Lemma 5.2, second part: find individual class centers

The argument introducing a neighbor \(j(i)\) and an independent copy \(Z_i'\) is currently compressed.

Before those definitions, write:

> The edgewise estimate controls sums involving two different classes. To obtain information about the variation within a single class, we compare two independent samples from that class, using the same neighboring class in both comparisons.

Retain the independent-copy argument.

Before defining \(m_i\), write:

> The comparison shows that two samples from the same class are typically close in the truncated distance. Averaging over one of the samples then provides a representative real value for that class.

Retain the exact estimate and selection of \(c_i\).

Do not describe \(c_i\) as the ordinary mean of \(Z_i\). The bounded-distance construction deliberately avoids requiring ordinary logarithmic moments.

### R1-P1-055 — Lemma 5.2, third part: recover simultaneous compatibility

Page 17. After summing the individual class errors, add:

> The values \(c_i\) represent the individual classes, but they need not yet satisfy the compatibility relations exactly. We now estimate the failure of these relations over the template edges.

Retain (5.6).

Before removing truncation, explain:

> The small-error assumption ensures that every edgewise deviation lies in the range where the truncated distance agrees with the ordinary absolute value.

Before the projection onto the kernel, write:

> We can therefore use the linear edge-sum operator to adjust the approximate class centers to exactly compatible ones.

Retain the signless Laplacian identity, projection and spectral estimate.

After the final bound, write:

> The result is a single compatible collection of scales, rather than a collection of unrelated local approximations.

Keep the observation that ordinary logarithmic moments have not been used.

## Section 5.2 — From factor mass to class size

### R1-P1-056 — Rewrite the opening, pages 17–18

Use:

> The preceding lemma controls the squared-factor mass near compatible scales. For the graph problem, however, we ultimately need to control the actual number of vertices in each class.
>
> These are different quantities: a set containing many vertices can carry little squared-factor mass if their factors are small.
>
> We therefore retain the vertices whose factors are sufficiently close to the compatible scale, and compare the cardinality of each retained class with its predicted size.

This distinction should be explicit before the lemma.

### R1-P1-057 — Introduce the quantities in Lemma 5.3 by their roles

Keep the mathematical statement unchanged.

Immediately before or after it, explain:

| Quantity | Meaning to explain |
|---|---|
| \(Y_i\) | Deviation of the logarithmic factor from its compatible class scale. |
| \(w_i\) | The real-valued predicted size of class \(i\). |
| \(S_i\) | The retained vertices whose deviations lie within the prescribed threshold. |
| \(N_i\) | The actual number of retained vertices. |
| \(b_i\) | The squared-factor mass discarded from the class. |

Do not introduce a new notation table in the final paper if these definitions can be explained naturally in two short paragraphs. The above table is a production guide.

### R1-P1-058 — Lemma 5.3, proof exposition

Before bounding \(b_i\), write:

> We first show that the vertices discarded from the classes carry little squared-factor mass.

Before the identity expressing \(N_i/w_i\) as an expectation, add:

> The next step converts the weighted probability distribution into a count of vertices. On the retained set, the individual weights are sufficiently close to the value predicted by the compatible scale.

Retain the expectation identity and all estimates.

Before the final nonemptiness observation, write:

> The estimate therefore controls the actual class size, not only its total factor mass.

Conclude by reminding the reader that the predicted sizes agree across all classes in the non-bipartite case and separately on each side in the bipartite case.

## Section 5.3 — Completing and balancing the classes

### R1-P1-059 — Separate the large-error case

Page 18. At the beginning of the proof of Theorem 5.1, explain:

> We now construct an ordinary blow-up on the retained vertex classes and count the number of edge changes.
>
> As before, sufficiently large approximation errors can be handled by the permitted empty target. It is only when the approximation error is small relative to the edge count that a nonempty rounded structure must be constructed.

Retain the definitions of \(E,R_0,K_F\), the thresholds and the empty-target estimate.

### R1-P1-060 — Explain normalization and applicability of the lemmas

Before (5.9), write:

> The common scale \(t\) is related to the total number of edges through the norms of the two matrices. We first use this relationship to express the block-error estimates in terms of the total approximation error and \(m\).

Retain (5.9)–(5.10).

After them, write:

> The small-error assumptions now ensure that both preceding rounding lemmas apply.

Keep the exact inequalities and thresholds.

### R1-P1-061 — Make the edge accounting transparent

Pages 18–19. Instead of allowing the error estimates to run together, present them in three explicitly separated paragraphs.

First: Delete edges outside the permitted blocks.

> Any edge in a position where the weighted template matrix is zero is incompatible with the target structure. We delete these edges first.

Retain the original accounting, including edges inside a class, forbidden blocks and zero rows.

Second: Add missing edges between retained adjacent classes.

> Between two retained classes joined by a template edge, the factors are close to compatible scales. A missing graph edge in such a position therefore incurs a definite amount of matrix approximation error.

Retain the lower bound for \(H_{vw}\) and the resulting estimate.

Third: Delete edges incident with discarded vertices in permitted blocks.

> We must also remove the existing edges in permitted blocks whose endpoints were discarded during the class-selection stage. These edges are controlled using both the original approximation error and the discarded squared-factor mass.

Retain all estimates on those edges.

Before (5.11), write:

> Combining these three types of changes gives a complete blow-up on the retained classes. Its class sizes, however, are not yet exactly balanced in the required sense.

This distinction between completing and balancing is crucial.

### R1-P1-062 — Explain the final trimming step

Replace the opening of the final balancing paragraph with:

> To obtain the required equality of class sizes, we trim the retained classes to a common size, or to a common size separately within each side of the bipartition. Every removed vertex is made isolated.
>
> The preceding class-size estimates bound the number of vertices that must be removed. The degrees in the intermediate complete blow-up then bound the number of additional edge deletions.

Retain the existing estimates and all constants.

After the final estimate, write:

> The total edit bound is obtained by adding the cost of completing the prescribed blocks to the cost of balancing their class sizes.

### R1-P2-063 — Clarify the exact classification

Keep the zero-error case and converse normalized-indicator construction.

Introduce them as:

> The zero-error case gives an exact structural classification of binary matrices having the prescribed weighted-template representation. Conversely, a blow-up with the required class sizes gives such a representation by using normalized class indicators.

Retain the statement about possible nonuniqueness due to symmetries or twin vertices.

## Lemma 5.4 — The five-cycle rounding constant

### R1-P1-064 — Explain why a special argument follows a general theorem

The reader may otherwise wonder why another rounding result is needed.

Before Lemma 5.4, insert:

> The general rounding theorem provides a constant depending only on the template. For the five-cycle, a more direct compatibility estimate gives a convenient explicit constant for the main graph theorem.

Keep the statement \(K_{C_5}=1000\).

### R1-P1-065 — Reorganize the proof of Lemma 5.4

Page 19. Before (5.12), write:

> For a connected non-bipartite template, the compatibility equations have no nonzero alternating solution. This permits a direct estimate of the truncated logarithmic deviations in terms of their edgewise sums.

Retain both cases used to establish (5.12).

After applying the estimate to the variables \(Z_i\), add:

> In this setting we can control the deviations from the compatible scales directly, without first selecting representative centers for each class.

Then divide the remainder into:
- The large-error empty-target case.
- The retained-class estimates.
- Completion and balancing of the classes.
- Substitution of the five-cycle parameters.

Preserve all numerical values. Do not spend several additional paragraphs repeating calculations that have already been explained in the general rounding theorem. Refer explicitly to the corresponding steps of Section 5.3.

### R1-P2-066 — Remark 5.5

Page 20. Retain the distinction between a supplied weighted factorization and the problem of computing one.

Explain the comparison with rank-one rounding in one coherent paragraph:

> For a single template edge, known rank-one rounding estimates provide stronger error dependence. The additional issue addressed here is simultaneous compatibility of the factors shared among several incident blocks.

Keep the citation and its stated scope.

Do not claim algorithmic advantages that the theorem does not establish.

## Corollary 5.6 — Rounding binary kernels

### R1-P2-067 — Explain the role of nonatomicity

Before the corollary, insert:

> The rounding argument also has a measure-theoretic version. Vertex classes are replaced by measurable sets, and their cardinalities by their measures.

Keep all assumptions and conclusions.

In the proof, immediately before the final trimming argument, explain:

> Nonatomicity is required at the trimming stage because the retained sets must be reduced to subsets of prescribed smaller measure.

Retain the existing proof details concerning bounded averaging, finite positive measures and pair-counting normalization.

### R1-P1-068 — Distinguish weighted kernels from binary kernels

Preserve the example \(A=cW\).

Introduce it with:

> It is important to distinguish the matrix stability result, which allows arbitrary nonnegative weights, from the rounding theorem, which uses the binary nature of the target.

Keep the two deficit conventions and the exact explanatory calculation.

End with:

> The appropriate normalization depends on whether one is measuring the squared matrix norm or the edge mass of a binary graph kernel.

This is a meaningful limitation and should remain clearly stated.

## Section 6 — The graph inequality and its optimal exponent

The purpose of this section is to bring the reader back to the original extremal graph problem. It should feel like the culmination of the paper.

### R1-P1-069 — Rewrite the opening

Page 20. Use:

> We can now return to the question posed at the beginning of the paper. The matrix stability theorem identifies the weighted five-cycle structure forced by near equality, while the rounding theorem converts that weighted structure into an ordinary balanced five-cycle blow-up.
>
> Combining these two results gives the desired graph inequality and its quantitative stability statement.

### R1-P1-070 — Organize the proof of Theorem 1.1 into three parts

Keep all mathematical content, but make the three conclusions individually identifiable.

The spectral inequality:

> The graph inequality follows directly from the matrix theorem, since the squared Frobenius norm of an adjacency matrix equals twice its number of edges.

Retain (1.1) and the corresponding argument.

The equality classification:

> At equality, the matrix theorem supplies an exact weighted five-cycle representation. Because the original matrix is binary, the positive factors within each class must be constant.

Retain the argument using a positive factor in a neighboring class.

Before the equations \(n_i n_{i+1}=t^2\), insert:

> The normalization of the columns now translates the binary block conditions into relations between the class sizes.

Retain the odd-cycle argument and converse.

The quantitative stability estimate:

> Near equality, the matrix theorem supplies an approximate rather than exact weighted representation. Lemma 5.4 converts this approximation into an actual graph, with the number of edge changes controlled by the original spectral deficit.

Retain the complete constant calculation and the empty-target alternative.

The reader should recognize the culmination of Sections 2–5 without having to reconstruct their relationship.

## Section 6.1 — Why a larger exponent fails

### R1-P1-071 — Rewrite the motivation

Page 21. Use:

> It remains to determine whether the square-root dependence on the spectral deficit can be improved.
>
> The obstruction comes from a simple perturbation of a balanced five-cycle blow-up: move one vertex from one class to a neighboring class, leaving the remaining class sizes unchanged. This produces a graph with only a small spectral deficit, but the imbalance requires a comparatively larger number of edge changes to remove.

Retain the existing family \(G_q\) and its five class sizes.

A small diagram contrasting the balanced sizes with the perturbed sizes would be helpful if it can be included economically. It is optional, and should not duplicate the existing Figure 1.

### R1-P1-072 — Explain the two estimates separately

The proof should be presented as two distinct tasks.

Part A: The spectral deficit is small.

Before introducing the compressed matrix \(B_q\), write:

> We first estimate the spectral deficit. The complete blow-up structure allows us to work with the corresponding five-dimensional weighted matrix instead of the full adjacency matrix.

Retain the compressed-matrix representation and all existing estimates.

Before using \(P_0\), add:

> We use the test matrix of the balanced five-cycle to estimate the spectral quantity for the perturbed blow-up.

Retain (6.1) and its explanation.

Part B: Every balanced target requires sufficiently many edits.

Before the edit lower bound, insert:

> A small spectral deficit alone does not establish the optimal exponent. We must also show that no balanced target on the same vertex set can be reached using substantially fewer edge changes.

Preserve the existing degree-discrepancy argument and the cases of targets with class size \(q\), smaller class sizes, and the empty target.

Present these as separate paragraphs with their purpose stated first.

### R1-P1-073 — Explain the conclusion about the exponent

Before the final contradiction involving an exponent \(\rho>1/2\), insert:

> The spectral estimate and the edit lower bound exhibit different orders of decay. The deficit is at most quadratic in the relative imbalance, whereas the necessary edit proportion is at least linear.

Retain the precise asymptotic contradiction.

Finish with:

> The exponent \(1/2\) is therefore an intrinsic feature of the stability statement, rather than an artifact of the estimates used in its proof.

Retain the final binary-kernel consequence, including its normalization and scope.

## Section 7 — Directional consequences and limits

### R1-P1-074 — Improve the opening of the final section

Replace the section heading, if desired, with: **Further consequences and scope of the two-mode bound**

Introduce the section with:

> The preceding arguments were developed to answer an extremal question for graphs, but the underlying directional and matrix estimates also have consequences outside the graph setting. We record several of them here, together with examples explaining the limitations of the two-mode result.

This makes Section 7 feel purposeful rather than like an accumulation of unrelated additional results.

## Section 7.1 — Circle measures and planar tight frames

### R1-P1-075 — Introduce the transport question

Page 22. Replace the opening with:

> The directional stability result controls both the locations of the directions and the masses associated with them. It is therefore natural to express the approximation in terms of a distance between probability measures.
>
> The Wasserstein distance provides such a formulation: it measures the cost of transporting one directional distribution to another.

Retain the precise definition of \(W_1\), the coupling notation and the definition of \(\pi_\phi\).

Explain:

> The target measures are the uniform distributions on rotated regular pentagons.

### R1-P1-076 — Corollary 7.1, clarify its relationship to Section 3

Before the statement, write:

> For isotropic measures, the total squared interaction is fixed. The relative energy inequality therefore becomes an absolute energy bound. The same recovery argument also provides a transport estimate for arbitrary circle measures.

Keep the entire corollary, including both the isotropic and general forms.

### R1-P1-077 — Explain the transport proof as two operations

Before the projection estimate:

> The transport proceeds in two stages. First, move each direction to its assigned pentagon vertex. Second, redistribute the surplus masses among the five vertices until every vertex carries mass one fifth.

Retain all calculations.

Before estimating the redistribution cost, explain:

> The first step controls the locations of the mass but may leave the five resulting masses unequal. Fourier inversion controls this remaining discrepancy.

Retain the surplus-mass argument and the circle-diameter bound.

### R1-P1-078 — Explain the sharpness example

Pages 22–23. Before introducing \(\mu_\varepsilon\), write:

> The square-root exponent cannot be improved even when the five directions are already exactly those of a regular pentagon. A small perturbation of their masses is sufficient to demonstrate the obstruction.

Retain all definitions and Fourier computations.

Before the coupling lower bound, explain:

> To obtain a lower bound on the transport distance, we use the first Fourier moment, which vanishes for every rotated uniform pentagon.

Retain the proof and optimality conclusion.

### R1-P2-079 — Improve the comparison with spherical-code stability

Page 23. Use:

> The comparison with stability results for spherical codes is instructive. Those results concern the positions of finite point configurations under geometric perturbations. The present formulation concerns probability measures, so both the locations of the directions and the distribution of their masses must be controlled.

Retain the precise description of the result in [3, Theorem 2], including its hypotheses and scope.

Do not generalize this distinction to all existing spherical-code or measure-stability literature.

### R1-P1-080 — Introduce planar tight frames intuitively

Replace the immediate introduction of the tight-frame identity with:

> A planar tight frame is another natural setting in which an isotropic directional distribution arises. The individual vectors in a frame need not have equal lengths. Nevertheless, weighting their directions by their squared lengths produces the directional distribution relevant to our energy estimate.

Retain the tight-frame definition and citation [2].

Before defining \(R(w)\), write:

> We are interested in the total contribution of negative inner products between pairs of frame vectors.

Retain the definition of \(R(w)\), the directional measure and Corollary 7.2.

### R1-P2-081 — Clarify the frame equality statement

After the corollary, explain:

> Equality concerns the total squared length assigned to each of the five rays. It does not require the frame vectors themselves to have equal lengths.

Keep the entire proof, including the trace identity, the isotropy relation and the unordered-pair normalization.

## Section 7.2 — Spectral restrictions and small violations of nonnegativity

### R1-P1-082 — Strengthen the motivation for the inverse spectral example

Page 24. Replace the opening with:

> The matrix inequality also provides a restriction in the inverse eigenvalue problem for symmetric nonnegative matrices. Given a list of real numbers, one may ask whether it can occur as the spectrum of such a matrix.
>
> Standard necessary conditions include constraints involving the largest eigenvalue and the power sums. The two-mode inequality supplies an additional necessary condition.

Retain the existing list of eigenvalues and its analysis.

End the example with:

> The example illustrates how the two-mode bound can exclude a candidate spectrum that passes the elementary tests considered above.

Do not imply that the inequality provides a complete characterization of realizable spectra.

### R1-P1-083 — Motivate the perturbation result

Before introducing the quantities \(B,e,p(A),D_A\), write:

> The nonnegativity assumption is essential to the sharp matrix theorem. It is nevertheless useful to understand what remains of the result when a matrix has a small entrywise negative part.
>
> We separate the nonnegative part from the negative perturbation and use the variational formulation to control the change in the selected spectral quantity.

Introduce the notation in two groups rather than all at once.

Retain the variational Lipschitz argument, the deficit definition, (7.3), and the example explaining why the correction is needed.

Keep the distinction between exact nonnegativity and approximate nonnegativity explicit.

## Section 7.3 — Why the two-mode constant cannot persist

### R1-P1-084 — Explain the purpose of the eight-vertex example

Replace the opening with:

> The results above determine the problem for two selected negative eigenvalues. It is natural to ask whether the same constant might remain valid when an additional negative eigenvalue is included. The following example shows that it does not.

Describe the eight-cycle with its four opposite-vertex edges in ordinary graph-theoretic language before introducing its circulant spectrum.

Retain all eigenvalue expressions and the displayed comparison.

The example should make the scope of the result clear, rather than appear as an unrelated final computation.

### R1-P2-085 — Replace the final paragraph

Use:

> Thus the two-mode constant cannot extend unchanged to three selected negative eigenvalues. More generally, the unrestricted cone-angle limit in [10] shows that the problem changes substantially when the number of negative modes is allowed to grow.
>
> The present paper identifies the exact two-mode extremal structure and gives quantitative control of nearly extremal graphs and matrices. The regular pentagon governs both the equality configuration and the corresponding stability estimates, while the rounding argument explains how this weighted geometric structure becomes an ordinary graph.

Do not add speculative future-work claims unless they are carefully qualified and already supported by the author's research programme.

# PART V — GLOBAL EDITORIAL AND PRESENTATION REQUIREMENTS

## R1-P1-086 — Notation audit throughout the manuscript

Conduct a systematic editorial notation audit.

| Existing notation or term | Required treatment |
|---|---|
| \(C_5\) | Clearly distinguish the five-cycle graph from its adjacency matrix whenever the context is potentially ambiguous. |
| \(s_r^-\) | Consistently describe it as a sum of selected negative eigenvalue squares. |
| \(P_-\) | Distinguish the entrywise negative part from spectral truncation. |
| \(\kappa\), \(c_*\) | Explain their respective roles before relying on them. |
| \(\delta_G,d_A,d_P,\Delta\) | Distinguish normalized graph deficit, matrix deficit, Gram deficit and directional deficit. |
| \(m,m_k\) | Make it clear when \(m\) denotes an edge count and when \(m_k\) denotes a Fourier moment. |
| \(\|\cdot\|_F\), \(\|\cdot\|_{L^2}\) | Identify the norm relevant to each setting. |
| Rays, directions and masses | Distinguish the directions of individual factors from aggregate squared-length weights. |
| \(A_F\) and the edge-sum map | Maintain visibly distinguishable notation. |
| \(E,E_{ij},\eta\) | Distinguish squared total error, squared block error and normalized block error. |
| \(w_i,N_i,b_i\) | Distinguish predicted class size, actual cardinality and discarded factor mass. |
| Matrix approximation and graph rounding | Do not refer to them interchangeably. |
| Weighted and binary kernels | Preserve the different normalization conventions. |

Avoid wholesale renaming of notation. Make only those changes that reduce genuine ambiguity, and check consistency everywhere a notation change is made.

## R1-P1-087 — Global mathematical pacing

The following production requirements apply to every section.

- Before a technical definition: Explain the problem that makes the definition useful.
- Before an important display: Give the reader a reason to expect the formula, or identify what it will measure.
- After an important display: Explain what information has been obtained if its significance is not evident.
- During a long proof: Break the argument at meaningful mathematical transitions.
- At the end of an important lemma: Explain what the result allows us to accomplish next.
- For an elementary calculation: Do not add unnecessary commentary merely to increase the amount of prose.

The goal is to reduce the number of simultaneous mathematical objects that the reader must hold in mind.

## R1-P1-088 — Preserve reproducibility of the technical arguments

Pay particular attention to the following locations:

| Location | Required production treatment |
|---|---|
| Lemma 2.1 | Make the purpose of each deficit comparison explicit. |
| Lemma 3.1 | Keep the certificate, factorizations, recurrence and Bernstein coefficient table together. |
| Proposition 3.2 | Separate the energy inequality, support recovery and mass recovery. |
| Lemma 3.3 | Explain how a single rotation supplies both types of control. |
| Lemma 4.1 | Separate directional alignment, length rescaling and Gram recovery. |
| Lemma 5.2 | Separate scalar control, within-class concentration and simultaneous compatibility. |
| Lemma 5.3 | Explain the conversion from weighted mass to vertex cardinality. |
| Theorem 5.1 | Separate all edge accounting categories and final trimming. |
| Lemma 5.4 | Explain why the specialized argument improves the explicit constant. |
| Section 6.1 | Separate spectral-deficit control from the edit-distance lower bound. |

These are the places where a specialist may currently be able to reconstruct the author's reasoning, but where a generalist mathematician must work unnecessarily hard to do so.

## R1-P1-089 — Literature and bibliography audit

Pages 5–6 and 25.

Preserve accurate attribution and verify the bibliography against the primary publications.

In particular, distinguish:

- The earlier five-cycle example.
- The known order-five cone-angle result.
- Established variational and cone-geometric methods.
- Established polynomial and harmonic-moment techniques.
- Established nonnegative rank-one rounding.
- The present manuscript's claimed arbitrary-order two-mode result, stability estimates, factor recovery and shared-template rounding theorem.

Verify the bibliographic details and status of the recent preprints that are cited directly in the prose. Use the journal's citation conventions consistently.

Do not add references merely to make the bibliography look longer. Equally, do not omit genuinely relevant literature to make the paper's contribution appear larger.

## R1-P2-090 — Improve the manuscript's vocabulary

Prefer natural, traditional mathematical language.

| Where appropriate, prefer | Rather than overusing |
|---|---|
| Recover the directions | Directional recovery machinery |
| Control the five masses | Mass recovery mechanism |
| Approximate the matrix | Deficit-to-distance pipeline |
| Weighted approximation | Structured surrogate |
| Compatible class sizes | Class-size enforcement |
| Apply the preceding estimate | Leverage the preceding machinery |
| This gives | This yields the desired outcome |
| It remains to show | The next critical challenge is |
| Move the vectors onto five rays | Perform directional alignment operations |

These are editorial preferences, not mandatory global substitutions.

Standard terms such as Gram matrix, Frobenius norm, signless Laplacian, Fourier moment, isotropy and stability estimate should be retained. Explain them rather than dilute their meaning.

## R1-P2-091 — Avoid repetitive signposting

The manuscript should not sound like a technical report describing its own organization at every opportunity.

In particular, avoid repeated stock constructions such as:

- “The key observation is that…”
- “The crucial point here is…”
- “It is worth emphasizing that…”
- “This is precisely what allows us to…”
- “The power of this approach lies in…”

Use such transitions only when genuinely warranted. A naturally written mathematical proof does not require every line to advertise its importance.

## R1-P1-092 — Actual PDF layout and reading density

Compile the revised manuscript using the venue's supported class and formatting conventions.

Inspect every rendered page individually.

Pay particular attention to the following:

| Original pages | Layout concern to inspect |
|---|---|
| 1–3 | Whether the main problem, result and illustration are readily discoverable. |
| 4–6 | Whether the matrix theorem and literature discussion are visually distinguishable. |
| 6–7 | Whether the variational reduction and transfer lemma are easy to navigate. |
| 8–11 | Density of the polynomial certificate, coefficient table, deficit identity and Fourier estimates. |
| 12–14 | Separation of the factor-recovery stages and kernel extension. |
| 15–17 | Introduction of template parameters, logarithmic variables and compatibility estimates. |
| 18–19 | Readability of the successive edge-accounting calculations. |
| 20–21 | Separation of the graph theorem and sharpness example. |
| 22–24 | Presentation of the secondary consequences without overwhelming the main result. |
| 25 | References, author metadata and required declarations. |

These are inspection priorities derived from the supplied manuscript text, not assertions that particular visual defects have already been confirmed.

Do not impose an arbitrary page limit. A slightly longer manuscript with substantially better exposition may be preferable to a compressed manuscript that is difficult to read.

## R1-P2-093 — Journal-specific presentation

Follow the current Graphs and Combinatorics submission guidelines: https://link.springer.com/journal/373/submission-guidelines

Check the title, abstract length, keywords, MSC classifications, author information, bibliography, figures, declarations, source-file requirements and journal formatting.

Use the locked author profile from the governing workflow. Do not infer or modify author identity or affiliation information.

For the replacement abstract, describe the stability conclusion in terms of edge additions and deletions, with the number of changes divided by \(m\), rather than a proportion of existing edges being changed. This distinction avoids ambiguity about additions. The replacement abstract in item 002 already incorporates this adjustment.

# PART VI — MANDATORY FINAL EDITORIAL ACCEPTANCE TEST

Before returning the revised manuscript, perform the following editorial reader tests.

- [ ] Within the first page, the reader understands the mathematical question and its answer.
- [ ] Within the opening of the introduction, the reader understands why the question matters.
- [ ] The closest prior results and the exact new contribution are explicitly distinguished.
- [ ] The inequality, equality classification and stability theorem are individually understandable.
- [ ] The independent mathematical value of the graph-template rounding theorem is apparent.
- [ ] Every technical section begins with motivation before substantial notation.
- [ ] The polynomial certificate is understandable in purpose before its coefficients are introduced.
- [ ] The recovery of directions and recovery of masses are clearly distinguished.
- [ ] The conversion from weighted factors to ordinary graph classes is explained step by step.
- [ ] The edge-edit accounting is organized into understandable categories.
- [ ] The optimal exponent examples are motivated before their computations.
- [ ] All original mathematical statements, arguments and exceptional cases are preserved.
- [ ] The actual compiled PDF has been inspected page by page.
- [ ] Journal requirements and locked author metadata have been checked.
- [ ] Every editorial issue has an explicit disposition and change record.

If any material editorial condition is not satisfied, do not describe the manuscript as submission-ready.

# PART VII — CODEX DELIVERABLES

Codex must return the revised LaTeX source and compiled manuscript through the authorized private immutable-commit workflow, together with an editorial resolution table.

Every editorial ID in this report must be addressed individually. Do not mark an entire section as resolved merely because its prose has been modified.

Use the following resolution-table structure:

| Field | Required information |
|---|---|
| Editorial ID | The corresponding stable ID from this report. |
| Original location | Page, section, paragraph or equation anchor. |
| Action taken | Exact description of the implemented change. |
| Revised location | Source lines and revised PDF page. |
| Disposition | Implemented, partially implemented, justified rejection or unresolved. |
| Mathematical preservation | Identify whether the change was purely editorial; disclose any separately authorized mathematical change. |
| Evidence | Exact revised passage or reference to the change record. |

Required final outputs:

1. Revised LaTeX source.
2. Revised compiled PDF.
3. Complete editorial resolution table covering all 93 editorial IDs.
4. Unified diff or equivalent precise change record.
5. Summary of the literature-positioning changes.
6. Report of every-page rendered inspection.
7. Disclosure of unresolved editorial concerns and any author-dependent decisions.

Return the actual revised manuscript for the second editorial review in the same conversation. Do not treat completion of the Codex revision as a substitute for that review.

# OVERALL ASSESSMENT

The paper's greatest selling point is the combination of four stated accomplishments:

- A sharp universal spectral bound: an exact constant governing the two most negative eigenvalues, without restricting graph order.
- Complete structural characterization: the extremal graphs are identified as balanced five-cycle blow-ups.
- Quantitative stability with an optimal exponent: near equality implies structural proximity, with the best possible deficit exponent.
- A broader mathematical method: the general rounding theorem has a scope extending beyond the particular five-cycle problem.

These contributions should become palpable through the exposition itself. The manuscript should not have to tell the editor that it is important; the editor should understand its importance from the problem, the comparison with prior work and the precision of the results.

Retain Graphs and Combinatorics as the target.

## Coverage and remaining limitations

This report contains 93 individually identified editorial revision instructions, covering the supplied 25-page manuscript from title to references. The actual review was based on the supplied manuscript text, not a verified immutable private source receipt. The complete rendered layout and the Extra High effort selection were not independently verified. The polar ice BLMS manuscript was not located in the connected Google Drive searches, so the recommendations follow the author's explicit description of its desired exposition rather than a claimed inspection of that manuscript.

Separate author action: Review the applicable LLM-use documentation requirement in the publisher's submission guidelines, accessed November 27, 2026: https://link.springer.com/journal/373/submission-guidelines. The relevant documentation belongs in Methods or a suitable alternative section, as applicable. This remains exclusively the author's responsibility; Codex must not draft, insert, restore or suggest declaration wording.

No mathematical verification was undertaken. These are comprehensive editorial instructions based on the actual supplied manuscript text, not a completed formal R1 gate or a guarantee of acceptance.
