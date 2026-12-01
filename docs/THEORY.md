---
title: "Better Exhaustiveness"
author: "Filippo Nardon, Giovanni Maria Zanchetta"
date: \today

geometry: margin=0.75in
toc: true
header-includes:
  - \usepackage{mathtools}
  - \usepackage{stmaryrd}
---

<!-- \usepackage[notextcomp]{stix2} -->

$$
\gdef \pp#1{\llbracket #1 \rrbracket}
\gdef \empty{\emptyset}
$$

### MiniGleam syntax

$$
\begin{array}{rcl}
s & \Coloneqq & e \mid \textit{let } x = e \mid \textit{assert } e \\
e & \Coloneqq & C(e, \dots, e) \mid x \\
& \mid & e == e \\
& \mid & \textit{case } e \; \{ p \mapsto e, \dots, p \mapsto e \} \\
& \mid & \{ s, \dots, s, e \} \\
v & \Coloneqq & C(v, \dots, v) \\
p & \Coloneqq & C(p, \dots, p) \mid x \mid p \textit{ as } x \mid \_ \\
C & \Coloneqq & \{ \text{constructors that appear as literals} \} \cup \{ \textit{True}, \textit{False} \}
\end{array}
$$

We assume there are no free variables, a case ruled out by Gleam's semantic analysis.

### Intraprocedural constructor analysis (domain definition)

For now we restrict the analysis to the intraprocedural case. In this case there is no need to compute the fixpoint of the constraints because there are no loops in the CFG of the body of a function. This is because Gleam does not allow for iteration. An advantage of this is that we obtain a valid state simply by performing a linear scan of the AST. Moreover, we can afford to use an infinite-height lattice as a state:

$\boxed{\textit{Val}} = \mathcal P_{\textit{fin}}(p)$

$\boxed{\textit{CVal}} = \mathcal P(v)$

$\boxed{\textit{State}} = \textit{Var} \to \textit{Val}$

We define the partial order based on the concretization function:

$\boxed{\gamma : p \to \textit{CVal}}$

$$
\gamma(p) = \{ v \mid \textit{matches}(v, p) \}
$$

$\boxed{\gamma : \textit{Val} \to \textit{CVal}}$
$$
\gamma(P) = \bigcup_{p \in P} \gamma(p)
$$

$\boxed{\textit{matches} : v \times p}$

$$
\dfrac{}{\textit{matches}(v, x)} \quad
\dfrac{}{\textit{matches}(v, \_)} \quad
\dfrac{\textit{matches}(v, p)}{\textit{matches}(v, p \textit{ as } x)} \\[10pt]
\dfrac{\textit{matches}(v_1, p_1) \quad \cdots \quad \textit{matches}(v_n, p_n)}{\textit{matches}(C(v_1, \dots, v_n), C(p_1, \dots, p_n))} \\[10pt]
$$

$\boxed{\sqsubseteq : \textit{Val} \times \textit{Val}}$

$$
\dfrac{\gamma(P) \subseteq \gamma(Q)}{P \sqsubseteq Q}
$$

$\boxed{\equiv : \textit{Val} \times \textit{Val}}$

$$
\dfrac{\gamma(P) = \gamma(Q)}{P \equiv Q}
$$

Then, we define operations between the abstract values:

$\boxed{\sqcap : p \times p \to \textit{Val}}$

$$
\begin{aligned}
p \sqcap \_ & = \{ p \} \\
p \sqcap x & = \{ p \} \\
\_ \sqcap p & = \{ p \} \\
x \sqcap p & = \{ p \} \\
(p \textit{ as } x) \sqcap q & = p \sqcap q \\
p \sqcap (q \textit{ as } x) & = p \sqcap q \\
C(p_1, \dots, p_n) \sqcap C(q_1, \dots, q_n) & = \{ C(r_1, \dots, r_n) \mid r_i \in p_i \sqcap q_i \} \\
p \sqcap q & = \empty & \text{otherwise}
\end{aligned}
$$

$\boxed{\sqcap : \textit{Val} \times \textit{Val} \to \textit{Val}}$

$$
P \sqcap Q = \bigcup_{p \in P, q \in Q} p \sqcap q
$$

$\boxed{\setminus : p \times p \to \textit{Val}}$

$$
\begin{aligned}
p \setminus \_ & = \empty \\
p \setminus x & = \empty \\
p \setminus (q \textit{ as } x) & = p \setminus q \\
(p \textit{ as } x) \setminus q  & = p \setminus q \\
\_ \setminus C(q_1, \dots, q_n) & = \{ D(\_, \dots, \_) \mid C \ne D \land D \text{ has the same type of } C \} \cup (C(\_, \dots, \_) \setminus C(q_1, \dots, q_n)) \\
x \setminus C(q_1, \dots, q_n) & = \{ D(\_, \dots, \_) \mid C \ne D \land D \text{ has the same type of } C \} \cup (C(\_, \dots, \_) \setminus C(q_1, \dots, q_n)) \\
\_ \setminus C & = \{ \_ \} & \text{ if } C \text{ is one of infinite constructors } \\
x \setminus C & = \{ \_ \} & \text{ if } C \text{ is one of infinite constructors } \\
C(p_1, \dots, p_n) \setminus C(q_1, \dots, q_n) & = \{ C(p_1, \dots, p_{i-1}, p', p_{i+1}, \dots p_n) \mid i \in \{ 1, \dots, n \} \land p' \in p_i \setminus q_i \} \\
p \setminus q & = \{ p \}
\end{aligned}
$$

$\boxed{\setminus : \textit{Val} \times \textit{Val} \to \textit{Val}}$

$$
\begin{aligned}
P \setminus \empty & = P \\
P \setminus \{ q_1, \dots, q_n \} & = (\bigcup_{p \in P} p \setminus q_1) \setminus \{ q_2, \dots, q_n \}
\end{aligned}
$$

Although we didn't prove it we expect the operations to satisfy:

$$
\begin{aligned}
\gamma(P \sqcap Q) & = \gamma(P) \cap \gamma(Q) \\
\gamma(P \setminus Q) & = \gamma(P) \setminus \gamma(Q) \\
\end{aligned}
$$

### Intraprocedural constructor analysis (analysis definition)

$\boxed{t : \textit{State} \times s \to \textit{State}}$

$$
\begin{aligned}
t(\sigma, \textit{let } x = e) & = \sigma[x \mapsto \textit{eval}(\sigma, e)] \\
t(\sigma, \textit{assert } x == e) & = \sigma[x \mapsto \sigma(x) \sqcap \textit{eval}(\sigma, e)] \\
t(\sigma, s) & = \sigma \\
\end{aligned}
$$

$\boxed{\textit{eval} : \textit{State} \times e \to \textit{Val}}$

$$
\begin{aligned}
\textit{eval}(\sigma, C(e_1, \dots, e_n)) & = \{ C(p_1, \dots, p_n) \mid p_i \in \textit{eval}(\sigma, e_i) \} \\
\textit{eval}(\sigma, x) & = \sigma(x) \\
\textit{eval}(\sigma, e_1 == e_2) & = \begin{cases} \{ \textit{True} \} & \text{if } \textit{eval}(\sigma, e_1) \equiv \textit{eval}(\sigma, e_2) \equiv \{ v \} \\ \{ \textit{False} \} & \text{if } \textit{eval}(\sigma, e_1) \sqcap \textit{eval}(\sigma, e_2) \equiv \empty \\ \{ \textit{True}, \textit{False} \} & \text{otherwise} \end{cases} \\
\textit{eval}(\sigma, \textit{case } e \; \{ p_i \mapsto e_i \}) & = \bigcup_{i \in \{ 1, \dots, n \}} \textit{branch}(\sigma, e, (\textit{eval}(\sigma, e) \setminus \{ p_1, \dots, p_{i-1} \}) \sqcap \{ p_i \}, p_i, e_i) \\
\textit{eval}(\sigma, \{ s_1, \dots, s_n, e \}) & = \textit{eval}(\cdot, e) \circ t(\cdot, s_n) \circ \dots \circ t(\cdot, s_2)(t(\sigma, s_1)) \\
\end{aligned}
$$

$\boxed{\textit{branch} : \textit{State} \times e \times \textit{Val} \times p \times e \to \textit{Val}}$

$$
\begin{aligned}
\textit{branch}(\sigma, x, P, p_i, e_i) & = \begin{cases} \textit{eval}(\textit{bind}(\sigma, P, p_i \textit{ as } x), e_i) & \text{if } P \not \equiv \empty \\ \empty & \text{otherwise} \end{cases} \\
\textit{branch}(\sigma, e, P, p_i, e_i) & = \begin{cases} \textit{eval}(\textit{bind}(\sigma, P, p_i), e_i) & \text{if } P \not \equiv \empty \\ \empty & \text{otherwise} \end{cases} & \text{otherwise}
\end{aligned}
$$

$\boxed{\textit{bind} : \textit{State} \times \textit{Val} \times p \to \textit{State}}$

$$
\begin{aligned}
\textit{bind}(\sigma, P, \_) & = \sigma \\
\textit{bind}(\sigma, P, x) & = \sigma[x \mapsto P] \\
\textit{bind}(\sigma, P, p \textit{ as } x) & = \textit{bind}(\sigma[x \mapsto P], P, p) \\
\textit{bind}(\sigma, P, C(p_1, \dots, p_n)) & = \textit{bind}(\cdot, P|_n, p_n) \circ \dots \circ \textit{bind}(\cdot, P|_2, p_2)(\textit{bind}(\sigma, P|_1, p_1)) \\
\end{aligned}
$$

$\boxed{\cdot |_i : \textit{Val} \to \textit{Val}}$

$$
P|_i = \bigcup_{p \in P} p|_i
$$

$\boxed{\cdot |_i : p \to \textit{Val}}$

$$
\begin{aligned}
\_|_i & = \{ \_ \} \\
x|_i & = \{ \_ \} \\
(p \textit{ as } x)|_i & = p|_i \\
C(p_1, \dots, p_n)|_i & = \{ p_i \}
\end{aligned}
$$

> - $(\textit{eval}(\sigma, e) \setminus \{ p_1, \dots, p_{i-1} \}) \sqcap p_i = \empty$ means the pattern is unreachable
> - $(\textit{eval}(\sigma, e) \setminus \{ p_1, \dots, p_n \})$ means the case expression is exhaustive
