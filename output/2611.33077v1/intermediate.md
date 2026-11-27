# QUATERNIONIC GEOMETRY OF SYMPLECTIC AND CONTACT PAIRS

Abstract. We introduce quaternionic analogues of symplectic pairs, contact-symplectic pairs and contact pairs. A hyper symplectic pair consists of three symplectic pairs whose sums form a positive quaternionic triple, while the contact analogues are defined through single or double symplectization. We prove that radial invariance of the induced complex structures is equivalent to the coincidence of the characteristic distributions, yielding a local product decomposition. Under a natural normalization, hyper contact-symplectic pairs are locally products of a 3-Sasakian and a hyper-Kähler manifold and induce canonical 3-quasi-Sasakian structures, whereas hyper contact pairs are locally products of two 3-Sasakian manifolds. We construct compact examples for which these local decompositions are not global. Finally, compact normalized hyper contact pairs have finite fundamental group and are finite quotients of products of compact 3-Sasakian manifolds, in contrast with normalized hyper contact-symplectic pairs, which may have infinite fundamental group.

Dedicated to the memory of David E. Blair, a mentor and a friend.

## 1. L'introduzione

Symplectic pairs are pairs of closed 2-forms of constant ranks whose kernel foliations are complementary; each form restricts to a symplectic form on the leaves of the kernel of the other. Related structures are contact-symplectic pairs, consisting of a 1-form and a closed 2-form, and contact pairs, consisting of two 1-forms. These structures are related by symplectization: if (α, ω) is a contact-symplectic pair on M, then (d(r2α/2), ω) is a symplectic pair on M × R>0, and if (α, β) is a contact pair on M, then (d(r2α/2), d(s2β/2)) is a symplectic pair on M × R2>0 (Lemmas 4.1 and 5.1).

In this paper we study quaternionic versions of these structures. Our starting point is the description of hyper-Kähler structures by triples of symplectic forms: by a result of Hitchin, three closed 2-forms that form a positive quaternionic triple at every point determine a hyper-Kähler structure, whose complex structures and metric are reconstructed algebraically from the forms (Lemmas 2.1 and 2.3). Accordingly, a hyper symplectic pair is a triple of symplectic pairs (ωi, ηi) such that the sums ωi + ηi form a positive quaternionic triple (Definition 3.1). Hyper contact-symplectic pairs and hyper contact pairs are defined by requiring that the lifted pairs above form hyper symplectic pairs on M ×R>0 and on M ×R2>0, respectively (Definitions 4.2 and 5.2). A manifold carrying a hyper contact-symplectic pair has dimension congruent to 3 modulo 4, and one carrying a hyper contact pair has dimension congruent to 2 modulo 4. In both cases the tangent bundle, stabilized by a trivial bundle of rank one or two, carries a quaternionic Hermitian structure (Propositions 4.3 and 5.4).

The three symplectic pairs of a hyper symplectic pair need not have common characteristic distributions (Example 3.6). Our main tool, Theorem 2.5, concerns a positive quaternionic triple Ωi = Ai + Bi in which the forms Ai and Bi are closed and have complementary kernels, together with a vector field R such that LRAi = 2Ai and LRBi = 0. It expresses LRIi in terms of the projections onto ker Bi along ker Ai, and shows that the reconstructed complex structures are invariant under R if and only if the kernels do not depend on i. In that case the manifold is locally the Riemannian product of two hyper-Kähler manifolds. The part of Theorem 2.5 that does not involve R (Remark 2.6) gives Theorem 3.4 for hyper symplectic pairs. Applied to the symplectizations, with R = r∂r, it shows that a hyper contact-symplectic pair or a hyper contact pair is radially invariant, that is, the complex structures of its symplectization are invariant under R, if and only if the characteristic distributions of the three pairs coincide (Theorems 4.4 and 5.6). In this case M splits locally as a product, and the forms are pulled back from the factors.

Our main local results concern normalized hyper pairs, that is, radially invariant ones whose lifted metric satisfies ̂ g(R, ·) = r dr, and also ̂ g(S, ·) = s ds with S = s∂s in the case of contact pairs. Combining the local splitting with a characterization of hyper-Kähler cones (Lemma 4.5), which relies on Kashiwada's theorem, we prove that a normalized hyper contact-symplectic pair is locally, with its canonical metric, the Riemannian product of a 3-Sasakian manifold and a hyper-Kähler manifold (Theorem 4.6). In particular M carries a canonical 3-quasi-Sasakian structure, with fundamental forms 1 2 dαi + ωi. Conversely, every 3-quasi-Sasakian manifold gives rise to a hyper contact-symplectic pair (Remark 4.7), in agreement with the local description of 3-quasi-Sasakian manifolds in and. Similarly, a normalized hyper contact pair is locally the Riemannian product of two 3-Sasakian manifolds (Theorem 5.7), and Proposition 5.8 describes the structure tensors that it induces on M.

These local product decompositions need not be global. Using foliated bundles, we construct compact manifolds with normalized hyper contact-symplectic pairs (Proposition 4.8 and Examples 4.9 and 4.10) and with normalized hyper contact pairs (Proposition 5.9 and Example 5.10) whose canonical splitting is not a global product. The two cases behave differently. For a normalized hyper contact pair both local factors have positive Ricci curvature; hence, on a compact manifold, the fundamental group is finite and the manifold is a finite quotient of a product of two compact simply connected 3-Sasakian manifolds (Proposition 5.11). In contrast, Example 4.10 gives compact manifolds with normalized hyper contact-symplectic pairs whose fundamental group is Z4m and whose characteristic leaves are not compact (Remark 5.12).

Conventions. All manifolds, forms, and distributions are smooth. The exterior derivative is defined by

$$
d \alpha ( X , Y ) = X ( \alpha ( Y ) ) - Y ( \alpha ( X ) ) - \alpha ( [ X , Y ] ) .
$$

It is related to the interior product and the Lie derivative by

$$
\mathrm{LX}= d \iota _ { X } + \iota _ { X } d .
$$

For a 2-form τ, write τ ♭X = ιXτ; when τ is nondegenerate, τ ♯ = (τ ♭ )-1. Powers of forms denote wedge powers. An index triple (i, j, k) is cyclic when it is an even permutation of (1, 2, 3). For a Hermitian structure we use Ωi(X, Y ) = g(X, IiY ). In a Sasakian manifold we have dα = 2g(·, φ·) and

$$
( \nabla _ { X } \phi ) Y = g ( X , Y ) \xi - \alpha ( Y ) X .
$$

## 2. Preliminary results

We recall some preliminary constructions that will be used in the following sections.

Lemma 2.1. Let V be a finite-dimensional real vector space, let V ∗ = HomR(V, R) be its dual space, and let Ω1, Ω2, Ω3 ∈ Λ 2V ∗ be nondegenerate alternating bilinear forms. For each i ∈ {1, 2, 3}, denote by

$$
b _ { i } = \Omega _ { i } ^ { \flat } \colon V \longrightarrow V ^ { * } , \quad v \longmapsto \iota _ { v } \Omega _ { i } = \Omega _ { i } ( v , \cdot ) ,
$$

the isomorphism induced by Ωi. Assume that, for all distinct i, j ∈ {1, 2, 3},

$$
b _ { i } ^ { - 1 } \circ b _ { j } = - b _ { j } ^ { - 1 } \circ b _ { i } .
$$

For each cyclic permutation (i, j, k) of (1, 2, 3), define

$$
I _ { i } \colon = - b _ { j } ^ { - 1 } \circ b _ { k } \colon V \longrightarrow V , \quad G _ { i } \colon = b _ { i } \circ I _ { i } \colon V \longrightarrow V ^ { * } .
$$

Then G1 = G2 = G3. Denote their common value by G: V -→ V ∗ and define

$$
g \colon V \times V \longrightarrow \mathbb { R } , \quad g ( v , w ) \colon = ( G ( v ) ) ( w ) .
$$

The bilinear form g is symmetric and nondegenerate. Moreover, the endomorphisms I1, I2, I3 satisfy

$$
I _ { i } ^ { 2 } = - \, I d _ { V } , \quad I _ { i } \circ I _ { j } = I _ { k } = - I _ { j } \circ I _ { i }
$$

for every cyclic permutation (i, j, k), and g(Iiv, Iiw) = g(v, w) for all v, w ∈ V and i ∈ {1, 2, 3}. Finally, for all v, w ∈ V and i ∈ {1, 2, 3},

$$
\Omega _ { i } ( v , w ) = g ( v , I _ { i } w ) , \quad g ( v , w ) = - \Omega _ { i } ( v , I _ { i } w ) .
$$

Proof. Fix a cyclic permutation (i, j, k) of (1, 2, 3). Using (2.1), we obtain

$$
I _ { i } ^ { 2 } = ( b _ { j } ^ { - 1 } \circ b _ { k } ) \circ ( b _ { j } ^ { - 1 } \circ b _ { k } ) = - ( b _ { j } ^ { - 1 } \circ b _ { k } ) \circ ( b _ { k } ^ { - 1 } \circ b _ { j } ) = - I d _ { V } \, .
$$

Furthermore,

$$
I _ { i } \circ I _ { j } = b _ { j } ^ { - 1 } \circ b _ { k } \circ b _ { k } ^ { - 1 } \circ b _ { i } = b _ { j } ^ { - 1 } \circ b _ { i } = - b _ { i } ^ { - 1 } \circ b _ { j } = I _ { k } .
$$

Applying this identity cyclically also gives Ij ◦ Ii = Ij ◦ (Ij ◦ Ik) = -Ik. Thus I1, I2, I3 satisfy the quaternionic identities. Composing (2.1) on the left by bi and on the right by b-1 i gives bi ◦ b-1 j = -bj ◦ b-1 i. Hence,

$$
G _ { i } = - b _ { i } \circ b _ { j } ^ { - 1 } \circ b _ { k } = b _ { j } \circ b _ { i } ^ { - 1 } \circ b _ { k } = - b _ { j } \circ b _ { k } ^ { - 1 } \circ b _ { i } = G _ { j } .
$$

Set G:= G1 = G2 = G3. Since G = bi ◦ Ii is a composition of isomorphisms, the associated bilinear form g(v, w) = (G(v))(w) = Ωi(Iiv, w) is nondegenerate. We next prove that g is symmetric. The definitions and (2.1) imply

$$
b _ { i } \circ I _ { j } = b _ { k } , \quad b _ { i } \circ I _ { k } = - b _ { j } .
$$

Since Ωj and Ωk are alternating, these identities yield Ωi(Iav, w) = Ωi(v, Iaw) for all a ∈ {j, k} v, w ∈ V. Therefore

$$
g ( v , w ) = - \Omega _ { i } ( v , I _ { i } w ) = \Omega _ { i } ( I _ { i } w , v ) = g ( w , v ) ,
$$

which proves symmetry and the second identity in (2.4). Replacing w by Iiw in that identity gives

$$
g ( v , I _ { i } w ) = - \Omega _ { i } ( v , I _ { i } ^ { 2 } w ) = \Omega _ { i } ( v , w ) ,
$$

which is the first identity in (2.4). Finally,

$$
g ( I _ { i } v , I _ { i } w ) = \Omega _ { i } ( I _ { i } ^ { 2 } v , I _ { i } w ) = - \Omega _ { i } ( v , I _ { i } w ) = g ( v , w ) .
$$

The metric g defined by (2.3) will be called the reconstructed metric from the nondegenerate alternating bilinear forms Ω1, Ω2, Ω3 satisfying (2.1).

Definition 2.2. A triple (Ω1, Ω2, Ω3) is a positive quaternionic triple if it satisfies Lemma 2.1 and the reconstructed metric g is positive definite.

For forms on a manifold the above conditions are imposed at every point. The following result is a reformulation in our language of a well-known result of Hitchin ().

Lemma 2.3. Let M be a smooth real manifold, and let Ω1, Ω2, Ω3 ∈ Ω 2 (M) be smooth closed 2-forms such that, at every point p ∈ M, the triple ((Ω1)p, (Ω2)p, (Ω3)p) is a positive quaternionic triple on TpM. Let I1, I2, I3: T M -→ T M and g be obtained by applying Lemma 2.1 pointwise, that is

$$
I _ { i } = - ( \Omega _ { j } ^ { \flat } ) ^ { - 1 } \circ \Omega _ { k } ^ { \flat }
$$

for every cyclic permutation (i, j, k) of (1, 2, 3), and

$$
g _ { p } ( v , w ) = - ( \Omega _ { i } ) _ { p } ( v , ( I _ { i } ) _ { p } w ) , \quad v , w \in T _ { p } M ,
$$

independently of i ∈ {1, 2, 3}. Then (g, I1, I2, I3) is a hyper-Kähler structure on M.

Remark 2.4. In the literature, the endomorphisms Ij are called Recursion Operators. In it was shown that, if a Recursion Operator squares to minus the identity, actually it is authomatically integrable.

Theorem 2.5. Let Ωi = Ai + Bi be a positive quaternionic triple on a manifold M. Assume that each Ai, Bi is closed, has constant rank, and satisfies

$$
\ker A _ { i } \oplus \ker B _ { i } = T M .
$$

Let R be a vector field such that

$$
\mathcal { L } _ { R } A _ { i } = 2 A _ { i } , \quad \mathcal { L } _ { R } B _ { i } = 0 .
$$

Denote by Ii, g the reconstructed structure according to Lemma 2.3 and set Πi = (Ω♭i )-1A♭i. Then Πi is the projection onto ker Bi along ker Ai, and

$$
\mathcal { L } _ { R } I _ { i } = 2 ( I _ { i } \Pi _ { k } - \Pi _ { j } I _ { i } )
$$

for any cyclic permutation (i, j, k). Moreover, the following conditions are equivalent:

(i) LRIi = 0 for i = 1, 2, 3;

(ii) Π1 = Π2 = Π3;

(iii) both ker Ai and ker Bi are independent of i.

If these conditions hold, the common projector Π is g-orthogonal, commutes with all Ii, and is parallel. Its image and kernel have dimensions divisible by 4. Locally, M is the Riemannian product of two hyper-Kähler manifolds, and Ai, Bi are the respective fundamental forms.

Proof. We first prove the assertion concerning the projectors. Fix i ∈ {1, 2, 3} and p ∈ M. We work on the vector space V = TpM. For brevity, write A = (Ai)p, B = (Bi)p, Ω = (Ωi)p = A + B, and

$$
P = ( \Pi _ { i } ) _ { p } = ( \Omega ^ { \flat } ) ^ { - 1 } \circ A ^ { \flat } \colon V \longrightarrow V .
$$

By (2.5), every v ∈ V admits a unique decomposition v = vA + vB, with vA ∈ ker A and vB ∈ ker B. For every w ∈ V, the definition of P implies

$$
\Omega ( P v , w ) = A ( v , w ) = A ( v _ { B } , w ) = A ( v _ { B } , w ) + B ( v _ { B } , w ) = \Omega ( v _ { B } , w ) ,
$$

where we have used vA ∈ ker A and vB ∈ ker B. Hence, Ω(P v - vB, w) = 0 for every w ∈ V. Since Ω is nondegenerate, it follows that P (vA + vB) = vB. Thus P is precisely the projection onto ker B along ker A. In particular, P |ker A = 0 and P |ker B = Idker B, and therefore

$$
P ^ { 2 } = P , \quad \ker P = \ker A , \quad \text {im } P = \ker B .
$$

As p was arbitrary, this proves that Πi is the smooth bundle projection onto ker Bi along ker Ai. In particular,

$$
\Pi _ { i } ^ { 2 } = \Pi _ { i } , \quad \ker \Pi _ { i } = \ker A _ { i } , \quad \text {im } \Pi _ { i } = \ker B _ { i } .
$$

These identities also prove the equivalence of (ii) and (iii). Next, differentiating Ii = -(Ω♭j )-1 Ω♭k and using LRΩa = 2Aa give

$$
\mathcal { L } _ { R } I _ { i } = 2 ( \Omega _ { j } ^ { \flat } ) ^ { - 1 } A _ { j } ^ { \flat } ( \Omega _ { j } ^ { \flat } ) ^ { - 1 } \Omega _ { k } ^ { \flat } - 2 ( \Omega _ { j } ^ { \flat } ) ^ { - 1 } A _ { k } ^ { \flat } = - 2 \Pi _ { j } I _ { i } + 2 I _ { i } \Pi _ { k } ,
$$

which proves (2.7). Now, assume (i) and set K = 1 2 LRg, a symmetric bilinear form. Differentiating g(IaX, IaY ) = g(X, Y ) shows that K is invariant under every Ia. Thus the endomorphism H defined by K(X, Y ) = g(HX, Y ) commutes with every Ia. Differentiating Ωi(X, Y ) = g(X, IiY ) now gives Ai(X, Y ) = K(X, IiY ) = Ωi(HX, Y ). Consequently Πi = H for every i, proving (ii). Conversely, assume (iii) and set E:= ker Bi, F:= ker Ai, which are independent of i by hypothesis. Thus T M = E ⊕ F. Denote by Π the projection onto E along F. By the first part of the proof, Π1 = Π2 = Π3 = Π. We first examine this decomposition pointwise. Fix p ∈ M and write

$$
V \colon = T _ { p } M , \quad E \colon = \mathcal { E } _ { p } , \quad F \colon = \mathcal { F } _ { p } , \quad \omega _ { i } \colon = ( \Omega _ { i } ) _ { p } .
$$

For every v ∈ E and w ∈ F, we have ωi(v, w) = (Ai)p(v, w) + (Bi)p(v, w) = 0, because w ∈ ker(Ai)p and v ∈ ker(Bi)p. Hence, if ωE i:= ωi|E×E, and ωF i:= ωi|F ×F, then ωi(vE + vF, wE +wF ) = ωE i (vE, wE)+ωF i (vF, wF ) for all vE, wE ∈ E and vF, wF ∈ F. Both restricted forms are nondegenerate. Indeed, if v ∈ E satisfies ωE i (v, w) = 0 for every w ∈ E, then, by the vanishing of the mixed terms, ωi(v, w) = 0 also for every w ∈ F. Thus ωi(v, ·) = 0 on V, and the nondegeneracy of ωi implies v = 0. The same argument applies to ωF i. The splitting V = E ⊕ F induces the identification

$$
V ^ { * } \longrightarrow E ^ { * } \oplus F ^ { * } , \quad \lambda \longmapsto ( \lambda | _ { E } , \lambda | _ { F } ) .
$$

This identification uses only the direct sum decomposition, not the metric. With respect to these decomposition, set

$$
b _ { i } ^ { E } \colon = ( \omega _ { i } ^ { E } ) ^ { \flat } \colon E \longrightarrow E ^ { * } , \quad b _ { i } ^ { F } \colon = ( \omega _ { i } ^ { F } ) ^ { \flat } \colon F \longrightarrow F ^ { * } .
$$

The preceding identities give

$$
\omega _ { i } ^ { \flat } = \begin{pmatrix} b _ { i } ^ { E } & 0 \\ 0 & b _ { i } ^ { F } \end{pmatrix} , \quad ( \omega _ { i } ^ { \flat } ) ^ { - 1 } = \begin{pmatrix} ( b _ { i } ^ { E } ) ^ { - 1 } & 0 \\ 0 & ( b _ { i } ^ { F } ) ^ { - 1 } \end{pmatrix} .
$$

It follows that, for each cyclic permutation (i, j, k),

$$
( I _ { i } ) _ { p } = - ( \omega _ { j } ^ { \flat } ) ^ { - 1 } \circ \omega _ { k } ^ { \flat } = \begin{pmatrix} - ( b _ { j } ^ { E } ) ^ { - 1 } \circ b _ { k } ^ { E } & 0 \\ 0 & - ( b _ { j } ^ { F } ) ^ { - 1 } \circ b _ { k } ^ { F } \end{pmatrix} .
$$

In particular, (Ii)p(E) ⊆ E, and (Ii)p(F ) ⊆ F. Since p was arbitrary, each Ii preserves both distributions E and F. Moreover, (Π)p acts as the identity on E and vanishes on F. Thus, for v = vE + vF,

$$
( I _ { i } ) _ { p } ( \Pi ) _ { p } v = ( I _ { i } ) _ { p } v _ { E } = ( \Pi ) _ { p } ( I _ { i } ) _ { p } v .
$$

Therefore IiΠ = ΠIi. Substituting Πj = Πk = Π into (2.7), we obtain LRIi = 2(IiΠ-ΠIi) = 0. This proves (i). We next verify the metric assertions. For v ∈ E and w ∈ F, we have gp(v, w) = -ωi (v, (Ii)pw) = 0, since (Ii)pw ∈ F and ωi(E, F ) = 0. Hence E and F are g-orthogonal. As Π is the identity on E and vanishes on F, it is therefore the g-orthogonal projection onto E. More explicitly, write

$$
I _ { Ei } ^ { E } \colon = ( I _ { i } ) _ { p } | _ { E } , \quad I _ { Fi } ^ { F } \colon = ( I _ { i } ) _ { p } | _ { F } .
$$

The block formulas (2.8) show that these are precisely the endomorphisms reconstructed from the restricted triples (ωE 1, ωE 2, ωE 3 ) and (ωF 1, ωF 2, ωF 3 ), respectively. The corresponding reconstructed bilinear forms satisfy

$$
- \omega _ { Ei } ^ { E } ( v , I _ { Ei } ^ { E } w ) = g _ { p } ( v , w ) \quad \text {for } v , w \in E ,
$$

$$
- \omega _ { Fi } ^ { F } ( v , I _ { Fi } ^ { F } w ) = g _ { p } ( v , w ) \quad \text {for } v , w \in F .
$$

Thus the metrics reconstructed on the two blocks are exactly gp|E×E and gp|F ×F. In particular, they are positive definite. Finally, the quaternionic identities for the Ii restrict to both E and F, because these subspaces are invariant under every (Ii)p. Consequently, each block is a quaternionic Hermitian vector space. Therefore dim E ≡ dim F ≡ 0 (mod 4). It remains and to prove the local product assertion and the parallelism of Π. Since the forms are closed and have constant rank, their kernel distributions E and F are integrable. Their complementarity gives a local product of leaves. For X ∈ Γ(E) and Y ∈ Γ(F), Cartan's formula gives

$$
\mathcal { L } _ { Y } A _ { i } = d ( \iota _ { Y } A _ { i } ) + \iota _ { Y } d A _ { i } = 0 , \quad \mathcal { L } _ { X } B _ { i } = d ( \iota _ { X } B _ { i } ) + \iota _ { X } d B _ { i } = 0 .
$$

Together with ιY Ai = 0 and ιXBi = 0, these identities show that Ai is pulled back from the E-factor and Bi from the F-factor. The blockwise reconstruction established above therefore gives a metric on each factor, and g is their Riemannian product. The restricted triples are positive and closed, so the two factors are hyper-Kähler by Lemma 2.3. The Levi-Civita connection of a product metric preserves both tangent summands. Since Π acts as the identity on one summand and as zero on the other, ∇Π = 0. □ Remark 2.6. Note that the statements in Theorem 2.5 concerning the projectors, the equivalence of (ii) and (iii), and the geometric conclusions under either of these two conditions remain valid without assuming the existence of R. The additional hypothesis (2.6) is needed only for (2.7) and for the equivalence with (i).

## 3. Hyper symplectic pairs

Recall that a symplectic pair (ω, η) of type (p, q) on a manifold of dimension 2p + 2q consists of two closed 2-forms such that

$$
\omega ^ { p } \wedge \eta ^ { q } \neq 0 , \quad \omega ^ { p + 1 } = 0 , \quad \eta ^ { q + 1 } = 0 .
$$

Then ω and η have constant ranks 2p and 2q, respectively, and

$$
T M = \ker \eta \oplus \ker \omega .
$$

Each form restricts to a symplectic form on the leaves of the kernel foliation of the other. For every symplectic pair, the form Ω = ω + η is symplectic. Indeed, it is closed and

$$
( \omega + \eta ) ^ { p + q } = \begin{pmatrix} p + q \\ p \end{pmatrix} \omega ^ { p } \wedge \eta ^ { q } \neq 0 .
$$

We refer to for more details on symplectic pairs.

Definition 3.1. A hyper symplectic pair on M is a triple of symplectic pairs (ω1, η1), (ω2, η2), (ω3, η3) such that the 2-forms Ωi:= ωi + ηi, i ∈ {1, 2, 3}, form a positive quaternionic triple on M. The complex structures and metric reconstructed from the Ωi, according to Lemma 2.1, are

$$
I _ { i } = - ( \Omega _ { j } ^ { \flat } ) ^ { - 1 } \circ \Omega _ { k } ^ { \flat } , \quad g ( X , Y ) = - \Omega _ { i } ( X , I _ { i } Y ) ,
$$

for cyclic (i, j, k). We call g the canonical metric of the hyper symplectic pair.

Proposition 3.2. A hyper symplectic pair determines a hyper-Kähler structure (g, I1, I2, I3) on M. In particular, dim M ≡ 0 (mod 4).

Proof. This is an immediate application of Lemmas 2.1 and 2.3, since dΩi = dωi +dηi = 0. □ Remark 3.3. The definition specifies more than a hyper-Kähler structure: it includes three decompositions of its fundamental forms into symplectic pairs. In general, the three pairs need not have common characteristic distributions.

For each i ∈ {1, 2, 3}, we set Ei:= ker ηi, Fi:= ker ωi, Πi:= (Ω♭i )-1 ◦ ω♭ i. The pointwise computation at the beginning of the proof of Theorem 2.5 shows that Πi is the projection onto Ei along Fi (note that the computation uses only the complementarity of the two kernels).

Theorem 3.4. Let (ωi, ηi)i=1,2,3 be a hyper symplectic pair. The following conditions are equivalent:

(i) The three symplectic pairs have common characteristic distributions, namely

$$
\ker \eta _ { 1 } = \ker \eta _ { 2 } = \ker \eta _ { 3 } = \mathcal { E } , \quad \ker \omega _ { 1 } = \ker \omega _ { 2 } = \ker \omega _ { 3 } = \mathcal { F } .
$$

(ii) The projectors satisfy Π1 = Π2 = Π3.

If these conditions hold, all three pairs have the same type (2l, 2m), for some l, m ≥ 0, and

$$
\mathrm{TM}= \mathcal { E } \oplus \mathcal { F } , \quad r a n k \, \mathcal { E } = 4 l , \quad r a n k \, \mathcal { F } = 4 m .
$$

The common projector Π is g-orthogonal, commutes with every Ii, and is parallel with respect to the Levi-Civita connection of g. Locally there is a Riemannian product

$$
( M , g ) \cong ( P ^ { 4 l } , g _ { P } ) \times ( Q ^ { 4 m } , g _ { Q } )
$$

of hyper-Kähler manifolds such that ωi = pr∗P ΩPi and ηi = pr∗Q ΩQi, where ΩPi and ΩQi are the respective fundamental forms. Conversely, globally defined forms admitting the local description above determine a hyper symplectic pair with common characteristic distributions.

Proof. Let (pi, qi) be the type of the symplectic pair (ωi, ηi), and write Ωi = ωi + ηi, Πi = (Ω♭i )-1 ◦ ω♭ i. By definition, the forms ωi, ηi are closed, have constant rank, and satisfy

$$
T M = \ker \eta _ { i } \oplus \ker \omega _ { i } .
$$

Moreover, (Ω1, Ω2, Ω3) is a positive quaternionic triple. We apply the part of Theorem 2.5 that does not require the existence of R (see Remark 2.6), with Ai = ωi and Bi = ηi. It follows that Πi is the projection onto ker ηi along ker ωi. In particular,

$$
\Pi _ { i } ^ { 2 } = \Pi _ { i } , \quad \text {im } \Pi _ { i } = \ker \eta _ { i } , \quad \text {ker } \Pi _ { i } = \ker \omega _ { i } .
$$

Thus, the equality of the three projectors is equivalent to the equality of their respective images and kernels, which proves the equivalence of (i) and (ii). Assume that these equivalent conditions hold, and put

$$
\mathcal { E } = \ker \eta _ { i } , \quad \mathcal { F } = \ker \omega _ { i } , \quad \Pi = \Pi _ { 1 } = \Pi _ { 2 } = \Pi _ { 3 } .
$$

By Theorem 2.5 we have

$$
\mathcal { E } \perp _ { g } \mathcal { F } , \quad I _ { i } \Pi = \Pi I _ { i } , \quad \nabla \Pi = 0 ,
$$

and the ranks of E and F are divisible by 4. Write rank E = 4l and rank F = 4m for some integers l, m ≥ 0. Since the ith symplectic pair has type (pi, qi), we have rank ωi = 2pi and rank ηi = 2qi. Using their kernels and the complementary splitting T M = E ⊕ F, we have

$$
2 p _ { i } = \dim M - r a n k \, \mathcal { F } = 4 l , \quad 2 q _ { i } = \dim M - r a n k \, \mathcal { E } = 4 m .
$$

Hence all three pairs have type (2l, 2m). Finally, by Theorem 2.5 we have, locally,

$$
( M , g ) \cong ( P ^ { 4 l } , g _ { P } ) \times ( Q ^ { 4 m } , g _ { Q } )
$$

with both factors hyper-Kähler and ωi = pr∗P ΩPi, ηi = pr∗Q ΩQi. Conversely, suppose the globally defined forms admit such a local product description. The forms ωi and ηi are closed and satisf ω2l+1 i = 0, η2m+1 i = 0, whereas

$$
\omega _ { i } ^ { 2 l } \wedge \eta _ { i } ^ { 2 m } = p r _ { P } ^ { * } \left ( ( \Omega _ { i } ^ { P } ) ^ { 2 l } \right ) \wedge p r _ { Q } ^ { * } \left ( ( \Omega _ { i } ^ { Q } ) ^ { 2 m } \right )
$$

is nowhere vanishing. Thus each (ωi, ηi) is a symplectic pair of type (2l, 2m). If Ji and Ki are the complex structures on P and Q, respectively, then Ii = Ji ⊕ Ki satisfy the quaternionic identities and are orthogonal for the product metric gP + gQ. Their fundamental forms are Ωi = ωi + ηi. Hence these sums form a positive quaternionic triple, so the given forms define a hyper symplectic pair. Moreover, on every such neighborhood, ker ηi = T P, ker ωi = T Q for all i, proving that the characteristic distributions are common. Since the forms are globally defined, these local verifications establish the asserted global properties. On the intersection of two such product neighborhoods, the forms Ωi = ωi + ηi are the restrictions of the same globally defined two-forms. Since the reconstructed endomorphisms are given pointwise by Ii = -(Ω♭j )-1 ◦ Ω♭k, they coincide on the overlap. The corresponding metrics also coincide, because g(X, Y ) = -Ωi(X, IiY ). Hence the locally reconstructed tensors glue to the globally defined structure determined by the forms Ωi. □ Example 3.5. Let P 4l and Q4m be hyper-Kähler manifolds, with fundamental forms ΩPi and ΩQi. On P × Q, the pairs (ωi, ηi) = (pr∗P ΩPi, pr∗Q ΩQi ) define a hyper symplectic pair of type (2l, 2m) with common characteristic distributions and canonical metric gP + gQ. For example, the product of flat quaternionic tori T 4l × T 4m gives compact examples.

Example 3.6. Common characteristic distributions are not automatic. Indeed let M = T 4 = R4/Z4, and let e0, e1, e2, e3 be the global closed 1-forms induced by the standard coordinate forms on R4. Denote their dual vector fields by e0, e1, e2, e3. For cyclic (i, j, k) in {1, 2, 3}, set

$$
\omega _ { i } = e ^ { 0 } \wedge e ^ { i } , \quad \eta _ { i } = - e ^ { j } \wedge e ^ { k } .
$$

Each (ωi, ηi) is a symplectic pair of type (1, 1), since ωi ∧ ωi = ηi ∧ ηi = 0 and ωi ∧ ηi = -e0 ∧ e1 ∧ e2 ∧ e3 ̸= 0. Their sums are the fundamental forms of the flat hyper-Kähler structure with metric g = ∑3a=0 ea ⊗ ea and complex structures given by

$$
I _ { i } e _ { 0 } = - e _ { i } , \quad I _ { i } e _ { i } = e _ { 0 } , \quad I _ { i } e _ { j } = e _ { k } , \quad I _ { i } e _ { k } = - e _ { j } .
$$

These formulas satisfy the quaternionic identities and Ωi = g(·, Ii·). Hence (3.7) defines a hyper symplectic pair. However, ker ωi = span{ej, ek} and ker ηi = span{e0, ei}, so both kernels depend on i ∈ {1, 2, 3}.

## 4. Hyper contact-symplectic pairs

A contact-symplectic pair (α, ω) of type (p, q) consists of a 1-form and a closed 2-form on a manifold of dimension 2p + 2q + 1 such that

$$
\alpha \wedge ( d \alpha ) ^ { p } \wedge \omega ^ { q } \neq 0 , \quad ( d \alpha ) ^ { p + 1 } = 0 , \quad \omega ^ { q + 1 } = 0 .
$$

The characteristic distributions are the complementary distributions defined by C(α) = ker α∩ ker dα and ker ω. The Reeb vector field Z is characterized by α(Z) = 1 and ιZdα = ιZω = 0.

Lemma 4.1. For a contact-symplectic pair of type (p, q), the forms A = d( r2 2 α) and B = ω on ̂ M = M × R>0 have complementary kernels

$$
\ker A = \mathcal { C } ( \alpha ) , \quad \ker B = \ker \omega \oplus \mathbb { R } \partial _ { r } .
$$

They have ranks 2p + 2 and 2q, respectively. Thus (A, B) is a symplectic pair of type (p + 1, q), and A + B is symplectic.

Proof. Let π: ̂ M = M × R>0 -→ M be the canonical projection. We use the same notation for the forms α, dα, and ω on M and for their pullbacks to ̂ M. Since A = d( r2 2 α), we have

$$
A = r \, d r \wedge \alpha + \frac { r ^ { 2 } } { 2 } \, d \alpha .
$$

Fix a point (x, r) ∈ ̂ M. Using the canonical identification T(x,r) ̂ M = TxM ⊕ R∂r, write an arbitrary tangent vector as v + a∂r, with v ∈ TxM, a ∈ R. Contracting (4.3), we obtain

$$
\iota _ { v + a \partial _ { r } } A = r \, \iota _ { v + a \partial _ { r } } ( d r \wedge \alpha ) + \frac { r ^ { 2 } } { 2 } \iota _ { v } d \alpha = r a \, \alpha - r \alpha ( v ) \, d r + \frac { r ^ { 2 } } { 2 } \iota _ { v } d \alpha .
$$

We first determine ker A. Suppose that ιv+a∂r A = 0. Evaluating (4.4) on ∂r 0 = (ιv+a∂r A)(∂r) = -rα(v). Since r > 0, it follows that α(v) = 0. Let Z denote the Reeb vector field of the contact-symplectic pair (α, ω), characterized by α(Z) = 1, ιZdα = 0, ιZω = 0. We regard Zx as a tangent vector to ̂ M with zero ∂r-component. Evaluating (4.4) on Zx gives

$$
0 = ( \iota _ { v + a \partial _ { r } } A ) ( Z _ { x } ) = r a \, \alpha ( Z _ { x } ) + \frac { r ^ { 2 } } { 2 } d \alpha ( v , Z _ { x } ) = r a ,
$$

because α(Z) = 1 and ιZdα = 0. Hence a = 0. Equation (4.4) now reduces to r2 2 ιvdα = 0, and therefore ιvdα = 0. We have proved that v ∈ ker α ∩ ker dα = C(α). Conversely, if v ∈ C(α), then α(v) = 0 and ιvdα = 0, so (4.4) immediately gives ιvA = 0. Thus

$$
\ker A = \mathcal { C } ( \alpha ) ,
$$

where C(α) is regarded as a subbundle of T ̂ M contained in the T M-factor. We next determine ker B. Since B = ω is pulled back from M, it contains no dr-component. Consequently, ιv+a∂r B = ιvω. Therefore ιv+a∂r B = 0 if and only if v ∈ ker ω, with no restriction on a. Hence

$$
\ker B = \ker \omega \oplus \mathbb { R } \partial _ { r } .
$$

We now verify the ranks. Since (α, ω) has type (p, q), (dα)p+1 = 0 and ωq+1 = 0, whereas α∧(dα)p ∧ωq is nowhere vanishing. In particular, (dα)p ̸= 0 and ωq ̸= 0. Thus rank(dα) = 2p and rank ω = 2q. For A, using (4.3) and (dr ∧ α) 2 = 0, (dα)p+1 = 0, we get (4.7)

$$
A ^ { p + 1 } = \left ( r \, d r \wedge \alpha + \frac { r ^ { 2 } } { 2 } d \alpha \right ) ^ { p + 1 } = ( p + 1 ) \, r \, d r \wedge \alpha \wedge \left ( \frac { r ^ { 2 } } { 2 } d \alpha \right ) ^ { p } = \frac { ( p + 1 ) r ^ { 2 p + 1 } } { 2 ^ { p } } \, d r \wedge \alpha \wedge ( d \alpha ) ^ { p } .
$$

Moreover, Ap+2 = 0. The form in (4.7) is nonzero, since dr ∧ α ∧ (dα)p ∧ ωq is a volume form on ̂ M. Hence rank A = 2p + 2. Since B = ω, we have rank B = 2q. Let us also verify explicitly that the two kernels are complementary. If u ∈ ker A ∩ ker B, then by (4.5)-(4.6) the vector u has no ∂r-component and satisfies

$$
\alpha ( u ) = 0 , \quad \iota _ { u } d \alpha = 0 , \quad \iota _ { u } \omega = 0 .
$$

Hence, ιu (α ∧ (dα)p ∧ ωq ) = 0. Since α ∧ (dα)p ∧ ωq is a volume form on M, contraction with it is injective on tangent vectors. Hence u = 0. Thus ker A ∩ ker B = {0}. Furthermore,

$$
\dim ( \ker A ) = \dim M - \text {rank} \, A = 2 q , \quad \dim ( \ker B ) = \dim M - \text {rank} \, B = 2 p + 2 .
$$

Since 2q + (2p + 2) = dim ̂ M, we conclude that T ̂ M = ker A ⊕ ker B. It remains to prove that A + B is symplectic. It is closed, since both forms are closed. To prove nondegeneracy, set n = p + q + 1, so that dim ̂ M = 2n. Since Ap+2 = 0, Bq+1 = 0, the only nonzero term in the binomial expansion of (A + B)n is the one containing Ap+1 and Bq. Therefore

$$
( A + B ) ^ { n } = \begin{pmatrix} n \\ p + 1 \end{pmatrix} A ^ { p + 1 } \wedge B ^ { q } = \begin{pmatrix} p + q + 1 \\ p + 1 \end{pmatrix} \frac { ( p + 1 ) r ^ { 2 p + 1 } } { 2 ^ { p } } \, d r \wedge \alpha \wedge ( d \alpha ) ^ { p } \wedge \omega ^ { q } .
$$

The right-hand side is nowhere vanishing. Hence A + B is nondegenerate and therefore symplectic. □ Definition 4.2. Let (αi, ωi), i = 1, 2, 3, be three contact-symplectic pairs on M, and let π: ̂ M = M × R>0 -→ M be the projection. The triple is called a hyper contact-symplectic pair if the pairs

$$
\widehat { \omega } _ { i } \colon = d \left ( \frac { r ^ { 2 } } { 2 } \pi ^ { * } \alpha _ { i } \right ) , \quad \widehat { \eta } _ { i } \colon = \pi ^ { * } \omega _ { i } , \quad i = 1 , 2 , 3 ,
$$

form a hyper symplectic pair on ̂ M in the sense of Definition 3.1.

Note that by Lemma 4.1, each (̂ωi, ̂ ηi) is already a symplectic pair; if the original pair has type (pi, qi), its lift has type (pi + 1, qi). Thus the additional requirement of Definition 4.2 is that

$$
\widehat { \Omega } _ { i } = \widehat { \omega } _ { i } + \widehat { \eta } _ { i } = d \left ( \frac { r ^ { 2 } } { 2 } \pi ^ { * } \alpha _ { i } \right ) + \pi ^ { * } \omega _ { i } , \quad i = 1 , 2 , 3
$$

form a positive quaternionic triple. Let (̂ g, I1, I2, I3) be the canonical hyper-Kähler structure of the lifted hyper symplectic pair, provided by Proposition 3.2, and put R = r∂r. The hyper contact-symplectic pair is called radially invariant if LRIi = 0 for all i. A radially invariant hyper pair is normalized if

$$
\hat { g } ( \hat { R } , \cdot ) = r \, d r .
$$

Its canonical metric is the metric on M induced by the inclusion M ∼= M × {1} ⊂ ̂ M.

Proposition 4.3. Let M be endowed with a hyper contact-symplectic pair. Then dim M ≡ 3 (mod 4), and T M ⊕ R carries a quaternionic Hermitian structure, where, with a slight abuse of notation, R denotes the trivial real line bundle over M.

Proof. By Definition 4.2, the lifted pairs on ̂ M = M × R>0 form a hyper symplectic pair. Proposition 3.2 gives a canonical hyper-Kähler structure (̂ g, I1, I2, I3) on ̂ M. In particular, for cyclic (i, j, k),

$$
I _ { i } ^ { 2 } = - \text {Id} , \quad I _ { i } I _ { j } = I _ { k } = - I _ { j } I _ { i } ,
$$

and

$$
\hat { g } ( I _ { i } U , I _ { i } V ) = \hat { g } ( U , V ) .
$$

Thus dim ̂ M = 4n for an integer n, and dim M = dim ̂ M - 1 = 4n - 1 ≡ 3 (mod 4). Let j1: M -→ ̂ M be the inclusion j1(x) = (x, 1). Restricting the ambient tangent bundle gives j ∗ 1T ̂ M ∼= T M ⊕ R∂r ∼= T M ⊕ R. The restrictions of ̂ g, I1, I2, I3 to this bundle satisfy the same identities and provide its quaternionic Hermitian structure. □ Theorem 4.4. A hyper contact-symplectic pair is radially invariant if and only if

$$
\mathcal { C } ( \alpha _ { 1 } ) = \mathcal { C } ( \alpha _ { 2 } ) = \mathcal { C } ( \alpha _ { 3 } ) = \mathcal { F } , \quad \ker \omega _ { 1 } = \ker \omega _ { 2 } = \ker \omega _ { 3 } = \mathcal { E } .
$$

In this case all three types are (2l + 1, 2m) for some l, m ≥ 0, and

$$
T M = \mathcal { E } \oplus \mathcal { F } , \quad \dim \mathcal { E } = 4 l + 3 , \quad \dim \mathcal { F } = 4 m .
$$

Locally M = P × N, the αi come from P, and the ωi come from N. The lifted hyper-Kähler metric is a local product of a radially invariant hyper-Kähler symplectization of P and a hyper-Kähler metric on N.

Proof. Let (pi, qi) be the type of (αi, ωi) and consider the lift on ̂ M = M × R>0

$$
\widehat { \omega } _ { i } = d \left ( \frac { r ^ { 2 } } { 2 } \alpha _ { i } \right ) , \quad \widehat { \eta } _ { i } = \omega _ { i } , \quad \widehat { \Omega } _ { i } = \widehat { \omega } _ { i } + \widehat { \eta } _ { i } .
$$

By Definition 4.2, these pairs form a hyper symplectic pair. We write (̂ g, I1, I2, I3) for its canonical structure and R = r∂r. Lemma 4.1 gives, at every (x, r) ∈ ̂ M,

$$
( \ker \widehat { \omega } _ { i } ) _ { ( x , r ) } = \mathcal { C } ( \alpha _ { i } ) _ { x } \oplus \{ 0 \} , \quad ( \ker \widehat { \eta } _ { i } ) _ { ( x , r ) } = ( \ker \omega _ { i } ) _ { x } \oplus \mathbb { R } \partial _ { r } .
$$

These kernels are complementary, and the ranks of the forms are 2pi + 2 and 2qi, respectively. Since the original forms are pulled back from M, LRαi = LRωi = 0. Lie differentiation commutes with exterior differentiation, so

$$
\mathcal { L } _ { R } \widehat { \omega } _ { i } = d \left ( \mathcal { L } _ { R } \left ( \frac { r ^ { 2 } } { 2 } \alpha _ { i } \right ) \right ) = 2 \widehat { \omega } _ { i } , \quad \mathcal { L } _ { R } \widehat { \eta } _ { i } = 0 .
$$

Theorem 2.5, applied with Ai = ̂ωi and Bi = ̂ ηi, therefore gives

$$
\mathcal { L } _ { R } I _ { i } = 0 \quad ( i = 1 , 2 , 3 ) \quad \Longleftrightarrow \quad \Pi _ { 1 } = \Pi _ { 2 } = \Pi _ { 3 } , \quad \tilde { \Pi } _ { i } \colon = ( \tilde { \Omega } _ { i } ^ { \flat } ) ^ { - 1 } \circ \widehat { \omega } _ { i } ^ { \flat } .
$$

By Theorem 3.4, equality of these projectors is precisely the condition that the lifted hyper symplectic pair have common characteristic distributions. Hence, in view of (4.13), we get (4.12). This proves the required equivalence. Assume henceforth that these conditions hold and put E = ker ωi, F = C(αi), T M = E ⊕ F. The common distributions on the lift are

$$
\hat { \mathcal { E } } = \ker \widehat { \eta } _ { i } = \pi ^ { * } \mathcal { E } \oplus \mathbb { R } \partial _ { r } , \quad \hat { \mathcal { F } } = \ker \widehat { \omega } _ { i } = \pi ^ { * } \mathcal { F } ,
$$

where π: ̂ M -→ M is the projection and pullback subbundles are identified with their horizontal lifts. Theorem 3.4 implies that these distributions are orthogonal, quaternionic and parallel for ̂ g. The rank-nullity theorem, using dim ̂ M = 2pi + 2qi + 2, gives

$$
\text {rank} \, \mathcal { E } = \dim M - \text {rank} \, \widehat { \eta } _ { i } = 2 p _ { i } + 2 , \quad \text {rank} \, \mathcal { F } = \dim M - \text {rank} \, \widehat { \omega } _ { i } = 2 q _ { i } .
$$

The ranks are independent of i and are divisible by 4 by Theorem 3.4. Since ̂ E contains ∂r, its rank is positive. We may therefore write 2pi + 2 = 4(l + 1), 2qi = 4m with l, m ≥ 0. Hence every original pair has type (2l + 1, 2m), and we have that rank E = 4l + 3 and rank F = 4m. We describe the factors on M in order to identify the product on the lift stated by Theorem 3.4. The distribution E = ker ω1 is integrable because ω1 is closed. For X, Y ∈ Γ(F), α1([X, Y ]) = -dα1(X, Y ) = 0. Also, LXdα1 = 0 by Cartan's formula, so that

$$
\iota _ { [ X , Y ] } d \alpha _ { 1 } = \mathcal { L } _ { X } ( \iota _ { Y } d \alpha _ { 1 } ) - \iota _ { Y } ( \mathcal { L } _ { X } d \alpha _ { 1 } ) = 0 .
$$

This proves the integrability of F. As in the proof of Theorem 3.4, Frobenius theorem gives local submersions with kernels F and E. Their product map has invertible differential because E ∩ F = {0}. After restriction to a smaller neighborhood, we obtain

$$
U \cong P ^ { 4 l + 3 } \times N ^ { 4 m } , \quad \mathcal { E } | _ { U } = T P , \quad \mathcal { F } | _ { U } = T N .
$$

We take the two local factors connected. For any Y ∈ Γ(F) and each i, we have αi(Y ) = 0, ιY dαi = 0, so that LY αi = d(αi(Y )) + ιY dαi = 0. These identities show that αi has no component on the N-factor and is independent of that factor. Explicitly, if X is lifted from P and Y from N, then Y (αi(X)) = (LY αi)(X) + αi([Y, X]) = 0. Thus there is a contact form αP i on P such that αi = pr∗P αP i. Similarly, the fact that, for any X ∈ Γ(E), ιXωi = 0 and LXωi = 0 show, by the pullback argument in Theorem 3.4, that ωi = pr∗N ωN i for a closed 2-form on N. The nonvanishing of αi ∧ (dαi) 2l+1 ∧ ω2m i implies the nonvanishing of both αP i ∧ (dαP i ) 2l+1 on P and (ωN i ) 2m on N. Thus the first form is indeed contact and the second is symplectic. Under the induced identification U × R>0 ∼= (P × R>0) × N, the common characteristic distributions are ̂ E = T (P × R>0) and ̂ F = T N. Moreover, the two families of lifted forms are pulled back from these very factors and are given there by ΩPi = d( r2 2 αP i ) and ωN i. Theorem 3.4 now gives a hyper-Kähler structure (̂ gP, J1, J2, J3) on P × R>0, with fundamental forms ΩPi. It also gives a hyper-Kähler structure (gN, K1, K2, K3) on N, with fundamental forms ωN i. Their metrics and endomorphisms are exactly the restrictions of the canonical reconstruction, so

$$
\widehat { g } = \widehat { g } _ { P } + g _ { N } , \quad I _ { i } = J _ { i } \oplus K _ { i } .
$$

Finally, on the first factor, LRΩPi = 2ΩPi. To verify the radial invariance of the reconstructed endomorphisms explicitly, write P+:= P × R>0 and, for a ∈ {1, 2, 3}, set

$$
b _ { a } \colon = ( \Omega _ { a } ^ { P } ) ^ { \flat } \colon T P _ { + } \longrightarrow T ^ { * } P _ { + } , \quad b _ { a } ( X ) = \iota _ { X } \Omega _ { a } ^ { P } .
$$

Each ba is a smooth vector bundle isomorphism, since ΩPa is nondegenerate. For every smooth vector field X on P+, the Lie derivative of ba is given by (LRba)(X) = LR(ba(X)) -ba([R, X]). Evaluating this 1-form on an arbitrary smooth vector field Y, we obtain

$$
( ( \mathcal { L } _ { R } b _ { a } ) ( X ) ) ( Y ) & = R ( \Omega _ { a } ^ { P } ( X , Y ) ) - \Omega _ { a } ^ { P } ( X , [ R , Y ] ) - \Omega _ { a } ^ { P } ( [ R , X ] , Y ) \\ & = ( \mathcal { L } _ { R } \Omega _ { a } ^ { P } ) ( X , Y ) \\ & = 2 \Omega _ { a } ^ { P } ( X , Y ) \\ & = ( 2 b _ { a } ( X ) ) ( Y ) .
$$

Since X, Y are arbitrary, this proves LRba = 2ba. We next compute the Lie derivative of the inverse bundle map b-1 a: T ∗P+ -→ T P+. Here, for any smooth 1-form λ,

$$
( \mathcal { L } _ { R } ( b _ { a } ^ { - 1 } a) ) ( \lambda ) = [ R , b _ { a } ^ { - 1 } a( \lambda ) ] - b _ { a } ^ { - 1 } a( \mathcal { L } _ { R } \lambda ) .
$$

Hence b-1 a ◦ ba = IdT P+ gives

$$
0 = \mathcal { L } _ { R } ( b _ { a } ^ { - 1 } \circ b _ { a } ) = \mathcal { L } _ { R } ( b _ { a } ^ { - 1 } ) \circ b _ { a } + b _ { a } ^ { - 1 } \circ ( \mathcal { L } _ { R } b _ { a } ) .
$$

The left-hand side is zero because (LR IdT P+ )(X) = [R, X] - [R, X] = 0. Composing the preceding identity on the right with b-1 a, we find

$$
\mathcal { L } _ { R } ( b _ { a } ^ { - 1 } ) = - b _ { a } ^ { - 1 } \circ ( \mathcal { L } _ { R } b _ { a } ) \circ b _ { a } ^ { - 1 } = - b _ { a } ^ { - 1 } \circ ( 2 b _ { a } ) \circ b _ { a } ^ { - 1 } = - 2 b _ { a } ^ { - 1 } .
$$

Finally, for every cyclic permutation (i, j, k), the reconstruction formula is Ji = -b-1 j ◦ bk. A further application of the Leibniz rule yields

$$
\mathcal { L } _ { R } J _ { i } = - \mathcal { L } _ { R } ( b _ { j } ^ { - 1 } ) \circ b _ { k } - b _ { j } ^ { - 1 } \circ ( \mathcal { L } _ { R } b _ { k } ) = 2 b _ { j } ^ { - 1 } \circ b _ { k } - 2 b _ { j } ^ { - 1 } \circ b _ { k } = 0 .
$$

Thus the reconstructed endomorphisms Ji are radially invariant. The metric formula ̂ gP = -ΩPi ( ·, Ji · ) then gives LR̂ gP = 2̂ gP. Thus the first factor is a radially invariant hyper-Kähler symplectization of P, and the second factor is hyper-Kähler. □ Lemma 4.5. Suppose the forms d(r2αi/2) define a positive quaternionic triple on P × R>0. If its metric satisfies ̂ g(R, ·) = r dr, then

$$
\widehat { g } = d r ^ { 2 } + r ^ { 2 } g _ { P }
$$

and the αi are the contact forms of a 3-Sasakian structure on (P, gP ).

Proof. Let R = r∂r and denote by δt: P × R>0 -→ P × R>0, δt(x, r) = (x, et r), the flow generated by R. For each i ∈ {1, 2, 3}, ̂Ωi = d( r2 2 αi). Since the forms αi are pulled back from P, we have δ∗ t αi = αi and therefore δ∗ t ̂Ωi = d( e2t r2 2 αi) = e2t ̂Ωi. Equivalently,

$$
\mathcal { L } _ { R } \Omega _ { i } = 2 \Omega _ { i } .
$$

We next consider the almost complex structures reconstructed algebraically from the triple. For every cyclic permutation (i, j, k), Ii = -(̂Ω♭j )-1 ◦ ̂Ω♭k. Since all three 2-forms are multiplied by the same factor e2t under δt, this factor cancels in the above expression. Hence δ∗ t Ii = Ii, or, equivalently,

$$
\mathcal { L } _ { R } I _ { i } = 0 .
$$

The reconstructed metric is characterized by ̂ g(U, V ) = -̂Ωi(U, IiV ). Using (4.15) and (4.16), we obtain δ∗ t ̂ g = e2t ̂ g, and consequently

$$
\mathcal { L } _ { R } \widehat { g } = 2 \widehat { g } .
$$

We now prove (4.14). First, as R = r∂r and r > 0, the condition ̂ g(R, ·) = r dr gives ̂ g(∂r, ·) = dr. Consequently,

$$
\widehat { g } ( \partial _ { r } , \partial _ { r } ) = 1 , \quad \widehat { g } ( \partial _ { r } , U ) = 0 \quad \text {for every } U \in \ker ( d r ) .
$$

Thus the radial direction is unit and orthogonal to the tangent spaces of the level sets of r. Let X, Y be arbitrary local vector fields on P, and denote by ~X, ~ Y their lifts to P × R>0, defined by ~X(p,r) = (Xp, 0) and ~ Y(p,r) = (Yp, 0) under the canonical product decomposition of the tangent bundle. These vector fields have zero radial component and are independent of r. Hence [∂r, ~X] = 0 and ~X(r) = 0, and therefore

$$
[ R , X ] = [ r \partial _ { r } , X ] = r [ \partial _ { r } , X ] - X ( r ) \partial _ { r } = 0 .
$$

The same holds for ~ Y. Using (4.17), we obtain

$$
2 \widehat { g } ( X , Y ) & = ( \mathcal { L } _ { R } \widehat { g } ) ( X , Y ) \\ & = R ( \widehat { g } ( \widetilde { X } , \widetilde { Y } ) ) - \widehat { g } ( [ R , \widetilde { X } ] , \widetilde { Y } ) - \widehat { g } ( \widetilde { X } , [ R , \widetilde { Y } ] ) \\ & = r \, \partial _ { r } ( \widehat { g } ( \widetilde { X } , \widetilde { Y } ) ) .
$$

As r > 0, the preceding identity gives ∂r (̂ g( ~X, ~ Y )) = 2r ̂ g( ~X, ~ Y ). Hence, by the product rule, (4.19)

$$
\partial _ { r } \left ( r ^ { - 2 } \widehat { g } ( \widetilde { X } , \widetilde { Y } ) \right ) = - 2 r ^ { - 3 } \widehat { g } ( \widetilde { X } , \widetilde { Y } ) + r ^ { - 2 } \partial _ { r } \left ( \widehat { g } ( \widetilde { X } , \widetilde { Y } ) \right ) = - 2 r ^ { - 3 } \widehat { g } ( \widetilde { X } , \widetilde { Y } ) + r ^ { - 2 } \frac { 2 } { r } \widehat { g } ( \widetilde { X } , \widetilde { Y } ) = 0 .
$$

Define a Riemannian metric gP on P by restricting ̂ g to the level set r = 1:

$$
( g _ { P } ) _ { p } ( v , w ) \colon = \widehat { g } _ { ( p , 1 ) } ( ( v , 0 ) , ( w , 0 ) ) , \quad v , w \in T _ { p } P .
$$

By (4.19) we have that, for any fixed p, the function

$$
r \longmapsto r ^ { - 2 } \widehat { g } _ { ( p , r ) } \left ( \bar { X } _ { ( p , r ) } , \bar { Y } _ { ( p , r ) } \right )
$$

is constant on R>0. Evaluating it at r = 1, we conclude that

$$
\widehat { g } _ { ( p , r ) } ( \tilde { X } _ { ( p , r ) } , \tilde { Y } _ { ( p , r ) } ) = r ^ { 2 } ( g _ { P } ) _ { p } ( X _ { p } , Y _ { p } ) .
$$

Combining (4.20) with (4.18), we obtain (4.14). Now we prove the final part of the Lemma. Define ̂ ξi:= -IiR on P × R>0. Since Ii is skew-adjoint with respect to ̂ g, ̂ g(R, ̂ ξi) = -̂ g(R, IiR) = 0. Thus ̂ ξi is tangent to the level sets of r. Moreover, using (4.16), we have [R, ̂ ξi] = -(LRIi)R - Ii[R, R] = 0. Since ̂ ξi(r) = 0, this gives 0 = [r∂r, ̂ ξi] = r[∂r, ̂ ξi]. Therefore ̂ ξi is independent of r and is the lift of a vector field ξi on P. From now on, we use the same notation for vector fields on P and their r-independent lifts. In particular, IiR = -ξi. For a vector field X lifted from P, the identity

$$
\widehat { \Omega } _ { i } = r \, d r \wedge \alpha _ { i } + \frac { r ^ { 2 } } { 2 } d \alpha _ { i }
$$

implies

$$
r ^ { 2 } \alpha _ { i } ( X ) = \widehat { \Omega } _ { i } ( R , X ) = \widehat { g } ( R , I _ { i } X ) = - \widehat { g } ( I _ { i } R , X ) = r ^ { 2 } g _ { P } ( \xi _ { i } , X ) .
$$

It follows that αi = gP (ξi, ·). The quaternionic identities and the orthogonality of the Ii also imply ̂ g(IiR, IjR) = r2 δij. Consequently,

$$
g _ { P } ( \xi _ { i } , \xi _ { j } ) = \delta _ { i j } , \quad \alpha _ { i } ( \xi _ { j } ) = \delta _ { i j } .
$$

The radial component of IiX is determined by

$$
\widehat { g } ( R , I _ { i } X ) = r ^ { 2 } \alpha _ { i } ( X ) .
$$

Since ̂ g(R, R) = r2, the vector field IiX - αi(X)R is tangent to the level sets of r. It commutes with R, because LRIi = 0, [R, X] = 0, and R(αi(X)) = 0. As above, it is therefore independent of r. In this way we obtain a tensor field φi: T P -→ T P characterized by

$$
I _ { i } X = \phi _ { i } X + \alpha _ { i } ( X ) R .
$$

Applying I 2 i = - Id to X and comparing tangential and radial components yields

$$
\phi _ { i } ^ { 2 } = - \, I d _ { T P } + \alpha _ { i } \otimes \xi _ { i } , \quad \alpha _ { i } \circ \phi _ { i } = 0 .
$$

Likewise, Iiξi = R gives φiξi = 0. The compatibility of ̂ g with Ii implies

$$
g _ { P } ( \phi _ { i } X , \phi _ { i } Y ) = g _ { P } ( X , Y ) - \alpha _ { i } ( X ) \alpha _ { i } ( Y ) .
$$

Thus (φi, ξi, αi, gP ) is an almost contact metric structure. For every cyclic permutation (i, j, k), applying IiIj = Ik = -IjIi to R and to tangent fields gives

$$
\phi _ { k } = \phi _ { i } \phi _ { j } - \alpha _ { j } \otimes \xi _ { i } = - \phi _ { j } \phi _ { i } + \alpha _ { i } \otimes \xi _ { j } , \\ \xi _ { k } = \phi _ { i } \xi _ { j } = - \phi _ { j } \xi _ { i } , \quad \alpha _ { k } = \alpha _ { i } \circ \phi _ { j } = - \alpha _ { j } \circ \phi _ { i } .
$$

Hence the three structures form an almost contact metric 3-structure. Furthermore, for every vector fields X, Y lifted from P,

$$
\frac { r ^ { 2 } } { 2 } d \alpha _ { i } ( X , Y ) = \widehat { \Omega } _ { i } ( X , Y ) = \widehat { g } ( X , I _ { i } Y ) = r ^ { 2 } g _ { P } ( X , \phi _ { i } Y ) .
$$

$$
d \alpha _ { i } ( X , Y ) = 2 g _ { P } ( X , \phi _ { i } Y )
$$

Therefore and (φi, ξi, αi, gP )i=1,2,3 is a contact metric 3-structure. By Kashiwada's theorem, every contact metric 3-structure is 3-Sasakian. Hence the αi are the contact forms of a 3-Sasakian structure on (P, gP ). □ Theorem 4.6. A normalized hyper contact-symplectic pair (αi, ωi)i∈{1,2,3} is locally, with its canonical metric, the product

$$
( M , g ) = ( P ^ { 4 l + 3 } , g _ { P } ) \times ( N ^ { 4 m } , g _ { N } ) ,
$$

where P is 3-Sasakian and N is hyper-Kähler. Conversely every such local product, with the forms globally defined, is a normalized hyper contact-symplectic pair. In particular M has a canonical 3-quasi-Sasakian structure of rank 4l + 3. Its fundamental forms are

$$
\Phi _ { i } = \frac { 1 } { 2 } d \alpha _ { i } + \omega _ { i } .
$$

Writing Zi for its Reeb fields, one has, for cyclic (i, j, k),

$$
\iota _ { Z _ { j } } \omega _ { i } = 0 \quad \text {for all } i , j , \quad \alpha _ { i } = \frac { 1 } { 2 } \iota _ { Z _ { j } } d \alpha _ { k } = - \frac { 1 } { 2 } \iota _ { Z _ { k } } d \alpha _ { j } , \quad [ Z _ { i } , Z _ { j } ] = 2 Z _ { k } .
$$

Proof. Let ̂ M = M × R>0 and R = r∂r, and denote by ̂ g the canonical metric of the lifted hyper symplectic pair. Its fundamental forms are

$$
\widehat { \Omega } _ { i } = d \left ( \frac { r ^ { 2 } } { 2 } \alpha _ { i } \right ) + \omega _ { i } .
$$

Let g be the canonical metric on M, obtained by restricting ̂ g to the hypersurface r = 1. By definition, the given hyper contact-symplectic pair is radially invariant and satisfies ̂ g(R, ·) = r dr. Thus, we can use Theorem 4.4. In particular, the distributions E = ker ωi and F = ker αi ∩ ker dαi are independent of i ∈ {1, 2, 3}, and

$$
\mathrm{TM}= \mathcal { E } \oplus \mathcal { F } , \quad r a n k \, \mathcal { E } = 4 l + 3 , \quad r a n k \, \mathcal { F } = 4 m .
$$

Every point of M has a neighborhood identified with a product U ∼= P × N, where E and F correspond to T P and T N, respectively. Under this identification,

$$
\alpha _ { i } = \alpha _ { i } ^ { P } , \quad \omega _ { i } = \omega _ { i } ^ { N } ,
$$

where αP i is a contact form on P and ωN i is a two-form on N. Theorem 3.4, applied to the lifted hyper symplectic pair as in the proof of Theorem 4.4, gives a local Riemannian product on the lift:

$$
U \times \mathbb { R } _ { > 0 } \cong ( P \times \mathbb { R } _ { > 0 } ) \times N , \quad \widehat { g } = \widehat { g } _ { P } + g _ { N } .
$$

Here ̂ gP is the hyper-Kähler metric reconstructed from d( r2 2 αP i ), whereas gN is the hyperKähler metric whose fundamental forms are ωN i. Since R is tangent to P × R>0, the normalization of ̂ g restricts to ̂ gP (R, ·) = r dr. Lemma 4.5 now implies ̂ gP = dr ⊗ dr + r2gP, where (P, gP ) is 3-Sasakian and the αP i are its defining contact forms. Consequently,

$$
\widehat { g } = d r \otimes d r + r ^ { 2 } g _ { P } + g _ { N } .
$$

$$
g = g _ { P } + g _ { N } .
$$

This proves the local Riemannian product (4.21), with P 3-Sasakian and N hyper-Kähler.

Now, let (φPi, ξP i, αP i, gP ) denote the 3-Sasakian structure on P, and (I N i, gN ) the hyperKähler structure on N, with ωN i (U, V ) = gN (U, I N i V ). Define on M the 2-forms

$$
\Phi _ { i } \colon = \frac { 1 } { 2 } d \alpha _ { i } + \omega _ { i } .
$$

Since g is nondegenerate, there exist unique smooth vector fields Zi and (1, 1) tensor fields φi on M such that

$$
g ( Z _ { i } , X ) = \alpha _ { i } ( X ) , \quad g ( X , \phi _ { i } Y ) = \Phi _ { i } ( X , Y )
$$

Restriction to r = 1 gives for all vector fields X, Y on M. On each local product P × N, the identities

$$
d \alpha _ { i } ^ { P } ( X , Y ) = 2 g _ { P } ( X , \phi _ { i } ^ { P } Y ) , \quad \omega _ { i } ^ { N } ( U , V ) = g _ { N } ( U , I _ { i } ^ { N } V )
$$

show that these globally defined tensors have the expressions

$$
Z _ { i } = ( \xi _ { i } ^ { P } , 0 ) , \quad \phi _ { i } = \phi _ { i } ^ { P } \oplus I _ { i } ^ { N } .
$$

The almost contact metric identities on P and the quaternionic Hermitian identities on N therefore give

$$
\phi _ { i } ^ { 2 } = - \text {Id} _ { T M } + \alpha _ { i } \otimes Z _ { i } , \ \ \alpha _ { i } ( Z _ { i } ) = 1 , \ \ g ( \phi _ { i } X , \phi _ { i } Y ) = g ( X , Y ) - \alpha _ { i } ( X ) \alpha _ { i } ( Y ) .
$$

For every cyclic permutation (i, j, k), the same decomposition implies

$$
\phi _ { k } & = \phi _ { i } \phi _ { j } - \alpha _ { j } \otimes Z _ { i } = - \phi _ { j } \phi _ { i } + \alpha _ { i } \otimes Z _ { j } , \\ Z _ { k } & = \phi _ { i } Z _ { j } = - \phi _ { j } Z _ { i } , \quad \alpha _ { k } = \alpha _ { i } \circ \phi _ { j } = - \alpha _ { j } \circ \phi _ { i } .
$$

On T P these are the 3-Sasakian identities, while on T N they reduce to the quaternionic identities for the I N i. Thus (φi, Zi, αi, g)i=1,2,3 is an almost contact metric 3-structure on M. Moreover,

$$
\alpha _ { i } ( Z _ { i } ) = 1 , \quad \iota _ { Z _ { i } } d \alpha _ { i } = 0 , \quad \iota _ { Z _ { i } } \omega _ { i } = 0 ,
$$

because locally Zi is the lift of ξP i. Hence Zi is also the Reeb vector field of the original contact-symplectic pair (αi, ωi). Now we show normality of (φi, Zi, αi) on P × N, namely the vanishing of the tensor

$$
\mathcal { N } _ { i } ( X , Y ) \colon = [ \phi _ { i } X , \phi _ { i } Y ] - \phi _ { i } [ \phi _ { i } X , Y ] - \phi _ { i } [ X , \phi _ { i } Y ] + \phi _ { i } ^ { 2 } [ X , Y ] + d \alpha _ { i } ( X , Y ) Z _ { i } .
$$

If X, Y are lifted from P, the local expressions for φi, Zi, αi identify Ni(X, Y ) with the lift of the normality tensor of (φPi, ξP i, αP i ). This vanishes because that structure is Sasakian. If X, Y are lifted from N, then dαi(X, Y ) = 0 and φi = I N i on these fields. Thus Ni(X, Y ) is the lift of the Nijenhuis tensor of I N i, which vanishes because (N, gN, I N i ) is Kähler. Finally, suppose X is lifted from P and Y is lifted from N. Then φiX is lifted from P, while φiY is lifted from N. Fields lifted from different factors commute, so

$$
\left ( X , Y \right ) = \left [ \phi _ { i } X , Y \right ] = \left [ X , \phi _ { i } Y \right ] = \left [ \phi _ { i } X , \phi _ { i } Y \right ] = 0 .
$$

Also dαi(X, Y ) = 0, since αi is pulled back from P. Hence Ni(X, Y ) = 0 in this case as well. The fundamental 2-form is, by construction, Φi = 1 2 dαi + ωi. Since dωi = 0, we have dΦi = 1 2 d2αi + dωi = 0. Therefore each (φi, Zi, αi, g) is quasi-Sasakian, and the resulting almost contact 3-structure is 3-quasi-Sasakian. To determine its rank, recall that αP i is a contact form on the (4l + 3)-dimensional factor P. Consequently,

$$
\alpha _ { i } \wedge ( d \alpha _ { i } ) ^ { 2 l + 1 } \neq 0 , \quad ( d \alpha _ { i } ) ^ { 2 l + 2 } = 0 .
$$

The first expression denotes a nowhere-zero (4l + 3)-form on M, obtained by pulling back the contact volume form on P. Hence each αi has constant class 4l + 3, which is the rank of the 3-quasi-Sasakian structure. Since any Zj is tangent to the P -factor, for all i, j we have ιZj ωi = 0. Fix a cyclic permutation (i, j, k). The almost contact 3-structure identities on P give φPk ξP j = -ξP i and φPj ξP k = ξP i. For an arbitrary vector field X = (XP, XN ) on the local product, we therefore obtain

$$
d \alpha _ { k } ( Z _ { j } , X ) = 2 g _ { P } ( \xi _ { j } ^ { P } , \phi _ { k } ^ { P } X _ { P } ) = - 2 g _ { P } ( \phi _ { k } ^ { P } \xi _ { j } ^ { P } , X _ { P } ) = 2 g _ { P } ( \xi _ { i } ^ { P } , X _ { P } ) = 2 \alpha _ { i } ( X ) .
$$

Similarly, dαj(Zk, X) = -2gP (φPj ξP k, XP ) = -2αi(X). Thus

$$
\alpha _ { i } = \frac { 1 } { 2 } \iota _ { Z _ { j } } d \alpha _ { k } = - \frac { 1 } { 2 } \iota _ { Z _ { k } } d \alpha _ { j } .
$$

Finally, for the Levi-Civita connection ∇P of the Sasakian factor, we have ∇PX ξP i = -φPi X. Hence

$$
[ \xi _ { i } ^ { P } , \xi _ { j } ^ { P } ] = \nabla _ { \xi _ { i } ^ { P } } ^ { P } \xi _ { j } ^ { P } - \nabla _ { \xi _ { j } ^ { P } } ^ { P } \xi _ { i } ^ { P } = - \phi _ { j } ^ { P } \xi _ { i } ^ { P } + \phi _ { i } ^ { P } \xi _ { j } ^ { P } = 2 \xi _ { k } ^ { P } .
$$

Lifting this identity to P × N gives [Zi, Zj] = 2Zk. All the identities in (4.23) are therefore established. Conversely, suppose that we have a local Riemannian product (P 4l+3, gP ) × (N 4m, gN ), where P is 3-Sasakian and N is hyper-Kähler. Let αi be the pullbacks of the defining contact forms on P, and let ωi be the pullbacks of the hyper-Kähler forms on N. For each i ∈ {1, 2, 3},

$$
\alpha _ { i } \wedge ( d \alpha _ { i } ) ^ { 2 l + 1 } \wedge \omega _ { i } ^ { 2 m }i
$$

is a volume form on the product, because it is the exterior product of a contact volume form on P and a symplectic volume form on N. Furthermore,

$$
( d \alpha _ { i } ) ^ { 2 l + 2 } = 0 , \quad \omega _ { i } ^ { 2 m + 1 } i= 0 , \quad d \omega _ { i } = 0 .
$$

Hence (αi, ωi) is a contact-symplectic pair of type (2l+1, 2m). The standard cone construction for a 3-Sasakian manifold (see ) gives a hyper-Kähler structure on P × R>0 with metric dr ⊗ dr + r2gP and fundamental forms d( r2 2 αi). The converse part of Theorem 3.4, applied to this cone and the hyper-Kähler manifold N, shows that

$$
\left ( d \left ( \frac { r ^ { 2 } } { 2 } \alpha _ { i } \right ) , \omega _ { i } \right ) _ { i = 1 , 2 , 3 }
$$

is a hyper symplectic pair. Its canonical metric is

$$
\widehat { g } = d r \otimes d r + r ^ { 2 } g _ { P } + g _ { N }
$$

$$
\widehat { \Omega } _ { i } = d \left ( \frac { r ^ { 2 } } { 2 } \alpha _ { i } \right ) + \omega _ { i } .
$$

with fundamental forms These are precisely the sums of the pairs prescribed in Definition 4.2. Hence the original structures form a hyper contact-symplectic pair. The complex structures of the cone factor satisfy LRI P i = 0, as in the first part of the proof of Lemma 4.5. The structures I N i on the second factor are independent of r. Therefore the product structures satisfy LRIi = 0. Moreover, recall that the metric constructed above is ̂ g = dr ⊗ dr + r2gP + gN. Here gP and gN denote the pullbacks of the metrics on P and N to (P × R>0) × N. Since the projections of R onto both P and N are zero, we have gP (R, U) = gN (R, U) = 0 for every vector field U on the product. Consequently,

$$
\widehat { g } ( R , U ) = d r ( R ) \, d r ( U ) + r ^ { 2 } g _ { P } ( R , U ) + g _ { N } ( R , U ) = r \, d r ( U ) .
$$

As U is arbitrary, this proves that ̂ g(R, ·) = r dr. Together with the radial invariance established above, this shows that the hyper contact-symplectic pair is normalized, and its canonical metric is ̂ g|r=1 = gP + gN. The algebraically reconstructed metric and endomorphisms are uniquely determined by these forms, so the local constructions agree on overlaps. The positivity, radial invariance, and normalization conditions hold on every such neighborhood and hence hold globally. This proves the converse. □ Remark 4.7. Every 3-quasi-Sasakian structure gives rise to a hyper contact-symplectic pair, but the construction differs between the non-3-cosymplectic and the 3-cosymplectic cases. In particular, the resulting hyper pair need not be normalized. Let (M 4n+3, φi, ξi, αi, g0)i=1,2,3 be a 3-quasi-Sasakian manifold, and denote its fundamental two-forms by Φi(X, Y ):= g0(X, φiY ). The subscript in g0 distinguishes the original metric from the canonical metric of the hyper pair constructed below. Recall that

$$
[ \xi _ { i } , \xi _ { j } ] = c \, \xi _ { k }
$$

for cyclic (i, j, k) and a real constant c.

The case c ̸= 0. Put λ = c/2 and let 4l + 3 be the rank of the 3-quasi-Sasakian structure, with m = n - l. By [11, Corollary 5.7], M is locally the Riemannian product

$$
( M , g _ { 0 } ) \cong ( P ^ { 4 l + 3 } , g _ { P } ) \times ( N ^ { 4 m } , g _ { N } ) ,
$$

where P is 3-λ-Sasakian and N is hyper-Kähler. The original tensors respect this local decomposition. In particular, αi is pulled back from P and, with the exterior derivative convention adopted here,

$$
d \alpha _ { i } = 2 \lambda \Phi _ { i } ^ { P } , \quad \Phi _ { i } = \Phi _ { i } ^ { P } + \Phi _ { i } ^ { N } .
$$

Here the forms on the two factors are understood as pulled back to the product. Define the global 2-forms on M

$$
\Theta _ { i } \colon = \Phi _ { i } - \frac { 1 } { 2 \lambda } d \alpha _ { i } .
$$

These forms are closed, since dΦi = 0 and d2αi = 0. On every local product neighborhood, Θi = ΦNi. Thus Θi is the hyper-Kähler form of the N-factor, extended by zero on the P -factor. In particular, the ordinary contact-symplectic pairs {(αi, Θj)}i,j=1,2,3 have type (2l + 1, 2m). Note that these are the pairs already described in [11, Corollary 5.9]. To obtain a normalized hyper contact-symplectic pair, set α′i:= λαi and ωi:= Θi. Indeed, on the P -factor the rescaled tensors

$$
\phi _ { i } ^ { \prime } = \phi _ { i } ^ { P } , \quad \xi _ { i } ^ { \prime } = \lambda ^ { - 1 } \xi _ { i } ^ { P } , \quad \alpha _ { i } ^ { \prime } = \lambda \alpha _ { i } ^ { P } , \quad g _ { P } ^ { \prime } = \lambda ^ { 2 } g _ { P }
$$

form a 3-Sasakian structure. In particular,

$$
d \alpha _ { i } ^ { \prime } = 2 \lambda ^ { 2 } g _ { P } ( \cdot , \phi _ { i } ^ { P } \cdot ) = 2 g _ { P } ^ { \prime } ( \cdot , \phi _ { i } ^ { \prime } \cdot ) .
$$

The converse part of Theorem 4.6 therefore applies to (P, g′P ) × (N, gN ). It follows that

$$
( \alpha _ { i } ^ { \prime } , \omega _ { i } ) _ { i = 1 , 2 , 3 } = ( \lambda \alpha _ { i } , \Theta _ { i } ) _ { i = 1 , 2 , 3 }
$$

is a normalized hyper contact-symplectic pair of type (2l + 1, 2m). More explicitly, the lifted forms

$$
\widehat { \Omega } _ { i } = d \left ( \frac { r ^ { 2 } } { 2 } \alpha _ { i } ^ { \prime } \right ) + \Theta _ { i }
$$

are the hyper-Kähler forms of the local product of the cone over (P, g′P ) with (N, gN ). Their reconstructed metric is ̂ g = dr ⊗ dr + r2λ2gP + gN. Hence the canonical metric on M is locally

$$
g _ { c a n } = \lambda ^ { 2 } g _ { P } + g _ { N } .
$$

This agrees with the original metric g0 = gP + gN precisely when λ2 = 1. In particular, when c = 2, so that λ = 1, no rescaling is required: (αi, Θi)i=1,2,3 is already normalized and gcan = g0.

The case c = 0. In this case the original structure is 3-cosymplectic (see [11, Theorem 3.7]). Thus dαi = 0 and dΦi = 0. Here we use the full fundamental forms Φi, rather than the forms Θi of the preceding construction, and consider

$$
( \alpha _ { i } , \omega _ { i } ) \colon = ( \alpha _ { i } , \Phi _ { i } ) .
$$

Since each (φi, ξi, αi, g0) is an almost contact metric structure, αi ∧ Φ 2n+1 i is a volume form on M, while Φ 2n+2 i = 0. Consequently, each (αi, Φi) is a contact-symplectic pair of type (0, 2n + 1). We verify that these three pairs satisfy Definition 4.2. Their lifted forms are

$$
\widehat { \Omega } _ { i } = d \left ( \frac { r ^ { 2 } } { 2 } \alpha _ { i } \right ) + \Phi _ { i } = r \, d r \wedge \alpha _ { i } + \Phi _ { i } .
$$

$$
\widehat { g } = r ^ { 2 } \, d r \otimes d r + g _ { 0 } , \quad T = \frac { 1 } { r } \partial _ { r } ,
$$

On M × R>0 define so that T is unit and orthogonal to the M-directions. Define endomorphisms by

$$
I _ { i } T = - \xi _ { i } , \quad I _ { i } X = \phi _ { i } X + \alpha _ { i } ( X ) T
$$

for vector fields X lifted from M. The almost contact metric 3-structure identities give

$$
I _ { i } ^ { 2 } = - \text {Id} , \quad I _ { i } I _ { j } = I _ { k } = - I _ { j } I _ { i } , \quad \widehat { g } ( I _ { i } U , I _ { i } V ) = \widehat { g } ( U , V ) .
$$

Moreover, if U = X + aT and V = Y + bT, then

$$
\hat { g } ( U , I _ { i } V ) & = \Phi _ { i } ( X , Y ) + a \alpha _ { i } ( Y ) - b \alpha _ { i } ( X ) \\ & = ( r \, d r \wedge \alpha _ { i } + \Phi _ { i } ) ( U , V ) \\ & = \widehat { \Omega } _ { i } ( U , V ) .
$$

Thus the lifted forms constitute a positive quaternionic triple. By Lemma 4.1, they are the sums of the symplectic pairs

$$
\left ( d \left ( \frac { r ^ { 2 } } { 2 } \alpha _ { i } \right ) , \Phi _ { i } \right ) .
$$

These pairs therefore form a hyper symplectic pair, whose canonical metric is precisely ̂ g. By Proposition 3.2, the reconstructed structure is hyper-Kähler. Applying Definition 4.2, we conclude that (αi, Φi)i=1,2,3 is a hyper contact-symplectic pair, and its canonical metric is the original metric gcan = g0. This hyper pair is not radially invariant. Indeed, with R = r∂r = r2T, we have IiR = -r2 ξi. The fields ξi are independent of r, and hence (LRIi)(R) = [R, IiR] - Ii[R, R] = -2r2 ξi ̸= 0. It is therefore not normalized. Its metric also satisfies ̂ g(R, ·) = r3 dr, In particular, by Remark 4.7, and provide non-trivial examples of hyper contact-symplectic manifolds. We now construct compact examples for which the canonical local product decomposition described in Theorem 4.6 does not extend to a global product.

Let B be a connected manifold, let ~B → B be its universal covering, on which π1(B) acts by deck transformations, and let ρ: π1(B) → Diff(F ) be a homomorphism. The foliated bundle with holonomy ρ is

$$
B \times _ { \rho } F \colon = ( B \times F ) / \pi _ { 1 } ( B ) , \quad \gamma \cdot ( b , y ) = ( \gamma b , \rho ( \gamma ) y ) .
$$

The action is free and properly discontinuous, thus ~B ×ρ F is a manifold, which fibres over B with fibre F, and the images of the slices ~B × {y} are the leaves of a foliation transverse to the fibres (see for a more detailed description). It is compact if B and F are compact.

For a 3-Sasakian manifold (P, φi, ξi, αi, gP ) we denote by Aut(P ) the group of isometries f of gP such that f ∗αi = αi for i = 1, 2, 3; such maps also preserve the ξi and the φi. For a hyper-Kähler manifold (N, gN, ωi) we denote by Aut(N) the group of isometries f with f ∗ωi = ωi for i = 1, 2, 3. For the standard 3-Sasakian sphere S4n+3 ⊂ Hn+1, whose Reeb fields are generated by right multiplication by i, j, k, the group Sp(n + 1), acting on the left, is contained in Aut(S4n+3 ) (see ). For a flat torus T 4m = Hm/Λ with the hyper-Kähler structure induced from Hm, all translations and the involution v ↦→ -v belong to Aut(T 4m), since the forms ωi have constant coefficients.

Proposition 4.8. Let (P 4l+3, gP ) be a 3-Sasakian manifold with contact forms αi, and let (N 4m, gN ) be a hyper-Kähler manifold with fundamental forms ωi. Let {B, F } = {P, N} and let ρ: π1(B) → Aut(F ) be a homomorphism. Then the pullbacks of the αi and of the ωi to ~B × F descend to forms, still denoted αi, ωi, on M = ~B ×ρ F, and (αi, ωi)i=1,2,3 is a normalized hyper contact-symplectic pair. Its canonical metric is induced by the product metric, E = ker ωi is tangent to the P -directions, and F = C(αi) to the N-directions. If P and N are compact, so is M.

Proof. Deck transformations preserve all the structure pulled back to ~B, and ρ takes values in Aut(F ). Hence the forms and the product metric on ~B × F are invariant under the action of π1(B), and they descend to M. Every point of M has a neighborhood isometric to an open subset of ~B × F, on which the descended forms are those of a local product of a 3-Sasakian and a hyper-Kähler manifold. The converse part of Theorem 4.6 shows that (αi, ωi) is a normalized hyper contact-symplectic pair with canonical metric induced by the product metric. The description of E and F follows from Theorem 4.4. □ Example 4.9. Let l ≥ 0 and m ≥ 1 be integers, and let Γ = {±1} ⊂ Sp(1) act on S4l+3 ⊂ Hl+1 by x ↦→ -x and on a flat torus T 4m by v ↦→ -v. Both maps are automorphisms, and the first action is free. Taking B = RP 4l+3 = S4l+3/Γ, which is 3-Sasakian, F = T 4m and ρ the second action, Proposition 4.8 gives a normalized hyper contact-symplectic pair on the compact manifold

$$
M = ( S ^ { 4 l + 3 } \times T ^ { 4 m } ) / \mathbb { Z } _ { 2 } , \quad ( x , v ) \sim ( - x , - v ) ,
$$

of dimension 4(l +m)+3. The leaf of F through the image of (x, v) is the image of {x}×T 4m, which is a torus T 4m. The leaf of E through the image of (x, v) is a copy of RP 4l+3 if v is one of the 2 4m half-periods, which satisfy v = -v, and a copy of S4l+3 otherwise. Since leaves of the same factor of a Riemannian product are all diffeomorphic, the splitting T M = E ⊕ F is not a global product. More generally, one may take B = S4l+3/Γ for any finite Γ ⊂ Sp(1) acting by left scalar multiplication, which is free, and any homomorphism ρ: Γ → Aut(N) to the automorphism group of a compact hyper-Kähler manifold.

Example 4.10. Let l ≥ 0 and m ≥ 1 be integers, let B = T 4m = R4m/Z4m with a flat hyper-Kähler structure induced from Hm, let F = S4l+3 be the standard 3-Sasakian sphere, and let ρ: Z4m → Sp(l + 1) be defined by

$$
\rho ( e _ { 1 } ) = e ^ { 2 \pi i \theta } \, I d , \quad \rho ( e _ { a } ) = I d \quad ( a \geq 2 ) ,
$$

with e2πiθ Id acting on Hl+1 by left multiplication and θ ∈ R \ Q. By Proposition 4.8, the compact manifold M = R4m ×ρ S4l+3 carries a normalized hyper contact-symplectic pair. The leaf of F = C(αi) through [v, y] is the image of R4m × {y}, and the stabilizer of y in Z4m is {n: n1 = 0}, because e2πin1θ y = y forces n1 = 0. Hence every leaf of F is diffeomorphic to R × T 4m-1 and is not compact; its closure is the image of R4m × {eity: t ∈ R}. The canonical splitting of T M does not become a global product after passage to any finite covering of M. Indeed, the lifted F-leaves remain noncompact, whereas the factor leaves of a product of compact manifolds are compact.

## 5. Hyper contact pairs

A contact pair (α, β) of type (p, q) on a manifold M of dimension 2p + 2q + 2 consists of two 1-forms such that

$$
\alpha \wedge ( d \alpha ) ^ { p } \wedge \beta \wedge ( d \beta ) ^ { q } \neq 0 , \quad ( d \alpha ) ^ { p + 1 } = ( d \beta ) ^ { q + 1 } = 0 .
$$

In particular rank dα = 2p and rank dβ = 2q. The characteristic distributions are

$$
\mathcal { C } ( \alpha ) = \ker \alpha \cap \ker d \alpha , \quad \mathcal { C } ( \beta ) = \ker \beta \cap \ker d \beta .
$$

The Reeb fields Z, W of the pair are uniquely determined by

$$
\alpha ( Z ) = \beta ( W ) = 1 , \quad \alpha ( W ) = \beta ( Z ) = 0 , \quad \iota _ { Z } d \alpha = \iota _ { Z } d \beta = \iota _ { W } d \alpha = \iota _ { W } d \beta = 0 .
$$

Since ker dα has rank 2q + 2 and contains Z, on which α does not vanish, C(α) has rank 2q + 1; similarly C(β) has rank 2p + 1. Moreover W ∈ C(α) and Z ∈ C(β). If u ∈ C(α) ∩ C(β), then u annihilates α, β, dα, dβ, so the contraction of u with the volume form (5.1) vanishes and u = 0. Since the ranks add up to dim M,

$$
T M = \mathcal { C } ( \alpha ) \oplus \mathcal { C } ( \beta ) ,
$$

We refer to for more details.

Lemma 5.1. For a contact pair of type (p, q), set on ̂ M = M × R2>0, with coordinates (r, s) on the second factor,

$$
A = d \left ( \frac { r ^ { 2 } } { 2 } \alpha \right ) , \quad B = d \left ( \frac { s ^ { 2 } } { 2 } \beta \right ) .
$$

Then

$$
\ker A = \mathcal { C } ( \alpha ) \oplus \mathbb { R } \partial _ { s } , \quad \ker B = \mathcal { C } ( \beta ) \oplus \mathbb { R } \partial _ { r } .
$$

The kernels are complementary and the ranks are 2p + 2 and 2q + 2, respectively. Thus (A, B) is a symplectic pair of type (p + 1, q + 1), and A + B is symplectic.

Proof. As in the proof of Lemma 4.1, we use the same notation for forms on M and for their pullbacks to ̂ M, and we identify T(x,r,s) ̂ M with TxM ⊕ R∂r ⊕ R∂s. We have

$$
A = r \, d r \wedge \alpha + \frac { r ^ { 2 } } { 2 } \, d \alpha , \quad B = s \, d s \wedge \beta + \frac { s ^ { 2 } } { 2 } \, d \beta .
$$

Let V = X + a∂r + b∂s, with X ∈ TxM and a, b ∈ R. By (5.5),

$$
\iota _ { V } A = r a \, \alpha - r \alpha ( X ) \, d r + \frac { r ^ { 2 } } { 2 } \iota _ { X } d \alpha .
$$

Assume ιV A = 0. Evaluating on ∂r gives 0 = -rα(X), hence α(X) = 0. Evaluating on the Reeb field Z and using α(Z) = 1, dr(Z) = 0 and ιZdα = 0 gives 0 = ra, hence a = 0. Then (5.6) reduces to r2 2 ιXdα = 0, so X ∈ ker dα. Thus X ∈ C(α) and a = 0, while b is arbitrary, because A has no ds-component. Conversely, every such vector lies in ker A by (5.6). This proves ker A = C(α) ⊕ R∂s. In the same way, we obtain ker B = C(β) ⊕ R∂r. By (5.2),

$$
\ker A \oplus \ker B = \mathcal { C } ( \alpha ) \oplus \mathcal { C } ( \beta ) \oplus \mathbb { R } \partial _ { r } \oplus \mathbb { R } \partial _ { s } = T M .
$$

Since rank C(α) = 2q + 1 and rank C(β) = 2p + 1, the kernels have ranks 2q + 2 and 2p + 2; as dim ̂ M = 2p + 2q + 4, we get rank A = 2p + 2 and rank B = 2q + 2. Since (dr ∧ α) 2 = 0 and (dα)p+1 = 0, the binomial expansion of (5.5) gives, exactly as in (4.7),

$$
A ^ { p + 1 } = \frac { ( p + 1 ) \, r ^ { 2 p + 1 } } { 2 ^ { p } } \, d r \wedge \alpha \wedge ( d \alpha ) ^ { p } , \quad A ^ { p + 2 } = 0 ,
$$

$$
B ^ { q + 1 } = \frac { ( q + 1 ) \, s ^ { 2 q + 1 } } { 2 ^ { q } } \, d s \wedge \beta \wedge ( d \beta ) ^ { q } , \quad B ^ { q + 2 } = 0 .
$$

and likewise Therefore

$$
A ^ { p + 1 } \wedge B ^ { q + 1 } = - \frac { ( p + 1 ) ( q + 1 ) \, r ^ { 2 p + 1 } s ^ { 2 q + 1 } } { 2 ^ { p + q } } \, d r \wedge d s \wedge \alpha \wedge ( d \alpha ) ^ { p } \wedge \beta \wedge ( d \beta ) ^ { q } ,
$$

which is nowhere zero by (5.1). Both forms are closed, being exact. Hence (A, B) is a symplectic pair of type (p + 1, q + 1). Finally, in the expansion of (A + B)p+q+2, as in (3.2), only the term containing Ap+1 ∧ Bq+1 survives, and then A + B is symplectic. □ Definition 5.2. Let (αi, βi), i = 1, 2, 3, be three contact pairs on M, and let π: ̂ M = M × R2>0 -→ M be the projection. The triple is called a hyper contact pair if the pairs

$$
\widehat { \omega } _ { i } \colon = d \left ( \frac { r ^ { 2 } } { 2 } \pi ^ { * } \alpha _ { i } \right ) , \quad \widehat { \eta } _ { i } \colon = d \left ( \frac { s ^ { 2 } } { 2 } \pi ^ { * } \beta _ { i } \right ) , \quad i = 1 , 2 , 3 ,
$$

form a hyper symplectic pair on ̂ M in the sense of Definition 3.1.

By Lemma 5.1, each (̂ωi, ̂ ηi) is already a symplectic pair. If the original pair has type (pi, qi), its lift has type (pi + 1, qi + 1). Thus the additional requirement of Definition 5.2 is that

$$
\widehat { \Omega } _ { i } = \widehat { \omega } _ { i } + \widehat { \eta } _ { i } = d \left ( \frac { r ^ { 2 } } { 2 } \pi ^ { * } \alpha _ { i } + \frac { s ^ { 2 } } { 2 } \pi ^ { * } \beta _ { i } \right ) , \quad i = 1 , 2 , 3 ,
$$

form a positive quaternionic triple.

Let (̂ g, I1, I2, I3) be the canonical hyper-Kähler structure of the lifted hyper symplectic pair, given by Proposition 3.2, and put R = r∂r, S = s∂s. The hyper contact pair is called radially invariant if LRIi = 0 for every i, and normalized if it is radially invariant and

$$
\hat { g } ( R , \cdot ) = r \, d r , \quad \hat { g } ( S , \cdot ) = s \, d s .
$$

Its canonical metric is the metric induced on the submanifold M ∼= M × {(1, 1)} ⊂ ̂ M.

Remark 5.3. The definition of radial invariance does not privilege R over S: for a hyper contact pair, LRIi = 0 if and only if LSIi = 0 for all i = 1, 2, 3. Indeed, the flow of R + S is (x, r, s) ↦→ (x, et r, ets), which multiplies all three forms (5.7) by the same factor e2t. Like at the beginning of the proof of Lemma 4.5, this factor cancels in Ii = -(̂Ω♭j )-1 ◦ ̂Ω♭k, so LR+SIi = 0, that is, LSIi = -LRIi. Equivalently, one may apply Theorem 2.5 once with (Ai, Bi, R) = (̂ωi, ̂ ηi, R) and once with (Ai, Bi, R) = (̂ ηi, ̂ωi, S): both give the same condition (iii).

Proposition 5.4. Let (αi, βi)i=1,2,3 be a hyper contact pair on M. Then dim M = 4n + 2 for some n ≥ 1, and T M ⊕ R2 carries a quaternionic Hermitian structure, where R2 denotes the trivial real plane bundle over M. Moreover, the six 1-forms α1, α2, α3, β1, β2, β3 are pointwise linearly independent.

Proof. By Proposition 3.2, the double symplectization ̂ M = M × R2>0 carries its canonical hyper-Kähler structure (̂ g, I1, I2, I3). Hence dim ̂ M ≡ 0 (mod 4) and dim M ≡ 2 (mod 4). Restricting the tangent bundle and these tensors to the unit section j1,1(x) = (x, 1, 1) gives

$$
j _ { 1 , 1 } ^ { * } T \widehat { M } \cong T M \oplus \mathbb { R } \partial _ { r } \oplus \mathbb { R } \partial _ { s } \cong T M \oplus \mathbb { R } ^ { 2 } ,
$$

with the induced quaternionic Hermitian structure. Along the unit section, the radial fields R = r∂r and S = s∂s satisfy

$$
\widehat { \Omega } _ { i } ( R , S ) = 0 , \quad \iota _ { R } \widehat { \Omega } _ { i } = \pi ^ { * } \alpha _ { i } , \quad \iota _ { S } \widehat { \Omega } _ { i } = \pi ^ { * } \beta _ { i } .
$$

Thus π∗αi = -̂ g(IiR, ·) and π∗βi = -̂ g(IiS, ·). The quaternionic Hermitian identities imply

$$
\widehat { g } ( I _ { i } \widehat { R } , I _ { j } \widehat { R } ) = \delta _ { i j } \widehat { g } ( \widehat { R } , \widehat { R } ) , \quad \widehat { g } ( I _ { i } \widehat { S } , I _ { j } \widehat { S } ) = \delta _ { i j } \widehat { g } ( \widehat { S } , \widehat { S } ) ,
$$

and, using ̂Ωk(R, S) = 0,

$$
\hat { g } ( I _ { i } R , I _ { j } S ) = \delta _ { i j } \hat { g } ( R , S ) .
$$

Consequently, the Gram matrix of the six vectors I1R, I1S, I2R, I2S, I3R, I3S consists of three copies of

$$
\begin{pmatrix} \widehat { g } ( R , R ) & \widehat { g } ( R , S ) \\ \widehat { g } ( R , S ) & \widehat { g } ( S , S ) \end{pmatrix} \cdot
$$

This matrix is positive definite because R and S are linearly independent. The six vectors, and hence their metric duals, are therefore linearly independent. Since the latter are pullbacks of the six forms on M, those forms are pointwise independent. In particular dim M ≥ 6, which completes the proof. □ Remark 5.5. Suppose that the three contact pairs (αi, βi) have types (hi, 0). Since dim M = 2hi + 2 for every i, we have h1 = h2 = h3 =: h. By Proposition 5.4, h = 2n ≥ 2. Each pair determines the 2-form

$$
\sigma _ { i } = d \alpha _ { i } + \alpha _ { i } \wedge \beta _ { i } .
$$

Since dβi = 0, we have

$$
d \sigma _ { i } = \beta _ { i } \wedge \sigma _ { i } , \quad \sigma _ { i } ^ { h + 1 } i= ( h + 1 ) \alpha _ { i } \wedge ( d \alpha _ { i } ) ^ { h } \wedge \beta _ { i } \neq 0 .
$$

Thus σi is locally conformally symplectic with Lee form βi, as in [6, Proposition 3.1]. By Proposition 5.4, the three Lee forms are pointwise linearly independent. This gives a different configuration from the locally conformal hyper-Kähler structures whose fundamental forms satisfy dΩi = θ ∧ Ωi for a common closed Lee form θ.

Theorem 5.6. A hyper contact pair is radially invariant if and only if

$$
\mathcal { C } ( \alpha _ { 1 } ) = \mathcal { C } ( \alpha _ { 2 } ) = \mathcal { C } ( \alpha _ { 3 } ) = \mathcal { F } , \quad \mathcal { C } ( \beta _ { 1 } ) = \mathcal { C } ( \beta _ { 2 } ) = \mathcal { C } ( \beta _ { 3 } ) = \mathcal { E } .
$$

In this case all three pairs have the same type (2l + 1, 2m + 1) for some l, m ≥ 0, and

$$
\mathrm{TM}= \mathcal { E } \oplus \mathcal { F } , \quad \text {rank } \mathcal { E } = 4 l + 3 , \quad \text {rank } \mathcal { F } = 4 m + 3 .
$$

Locally M = P × Q, all the αi are pulled back from contact forms on P, and all the βi from contact forms on Q. The lifted hyper-Kähler metric is the Riemannian product of radially invariant hyper-Kähler symplectizations of P and of Q.

Proof. Let (pi, qi) be the type of the ith contact pair. By Definition 5.2, the forms

$$
\widehat { \omega } _ { i } = d \left ( \frac { r ^ { 2 } } { 2 } \alpha _ { i } \right ) , \quad \widehat { \eta } _ { i } = d \left ( \frac { s ^ { 2 } } { 2 } \beta _ { i } \right )
$$

define a hyper symplectic pair on ̂ M = M × R2>0. By Lemma 5.1, at every point of ̂ M,

$$
\ker \widehat { \omega } _ { i } = \mathcal { C } ( \alpha _ { i } ) \oplus \mathbb { R } \partial _ { s } , \quad \ker \widehat { \eta } _ { i } = \mathcal { C } ( \beta _ { i } ) \oplus \mathbb { R } \partial _ { r } ;
$$

these kernels are complementary, and the forms have constant ranks 2pi + 2 and 2qi + 2. Since αi, βi and s do not depend on r,

$$
\mathcal { L } _ { R } \widehat { \omega } _ { i } = d \left ( \mathcal { L } _ { R } \left ( \frac { r ^ { 2 } } { 2 } \alpha _ { i } \right ) \right ) = 2 \widehat { \omega } _ { i } , \quad \mathcal { L } _ { R } \widehat { \eta } _ { i } = 0 .
$$

Hence Theorem 2.5 applies with Ai = ̂ωi and Bi = ̂ ηi: radial invariance holds if and only if both ker ̂ωi and ker ̂ ηi are independent of i. By (5.10), this is exactly (5.9). This proves the equivalence. Assume henceforth that these conditions hold, so that T M = E ⊕ F by (5.2). The common characteristic distributions of the lift are

$$
\hat { \mathcal { E } } = \ker \widehat { \eta } _ { i } = \pi ^ { * } \mathcal { E } \oplus \mathbb { R } \partial _ { r } , \quad \hat { \mathcal { F } } = \ker \widehat { \omega } _ { i } = \pi ^ { * } \mathcal { F } \oplus \mathbb { R } \partial _ { s } ,
$$

where pullback subbundles are identified with their horizontal lifts. By Theorem 3.4, they are orthogonal, quaternionic and parallel for ̂ g; in particular their ranks are divisible by 4. By the rank-nullity theorem,

$$
\text {rank} \, \mathcal { E } = \dim M - \text {rank} \, \widehat { \eta } _ { i } = 2 p _ { i } + 2 , \quad \text {rank} \, \mathcal { F } = \dim M - \text {rank} \, \widehat { \omega } _ { i } = 2 q _ { i } + 2 .
$$

Both ranks are positive, since ̂ E ∋ ∂r and ̂ F ∋ ∂s. Hence 2pi+2 = 4(l+1) and 2qi+2 = 4(m+1) for some l, m ≥ 0 independent of i, that is,

$$
p _ { i } = 2 l + 1 , \quad q _ { i } = 2 m + 1 , \quad \text {rank} \, \mathcal { E } = 2 p _ { i } + 1 = 4 l + 3 , \quad \text {rank} \, \mathcal { F } = 2 q _ { i } + 1 = 4 m + 3 .
$$

Both distributions are integrable. For F = C(α1) this is the computation in the proof of Theorem 4.4: if X, Y ∈ Γ(F), then α1([X, Y ]) = -dα1(X, Y ) = 0 and ι[X,Y ]dα1 = LX(ιY dα1) - ιY (LXdα1) = 0, because LXdα1 = dιXdα1 = 0. The same computation with β1 applies to E = C(β1). Since E ∩ F = {0}, the Frobenius theorem gives, after shrinking, a local product

$$
U \cong P ^ { 4 l + 3 } \times Q ^ { 4 m + 3 } , \quad \mathcal { E } | _ { U } = T P , \quad \mathcal { F } | _ { U } = T Q ,
$$

with connected factors. For Y ∈ Γ(F) and X ∈ Γ(E),

$$
\alpha _ { i } ( Y ) = 0 , \quad \mathcal { L } _ { Y } \alpha _ { i } = d ( \alpha _ { i } ( Y ) ) + \iota _ { Y } d \alpha _ { i } = 0 , \quad \beta _ { i } ( X ) = 0 , \quad \mathcal { L } _ { X } \beta _ { i } = d ( \beta _ { i } ( X ) ) + \iota _ { X } d \beta _ { i } = 0 .
$$

As in the proof of Theorem 4.4, it follows that αi = pr∗P αP i and βi = pr∗Q βQ i for 1-forms αP i on P and βQ i on Q. The volume form (5.1) of the ith pair is, up to sign, the exterior product of pr∗P (αP i ∧ (dαP i ) 2l+1 ) and pr∗Q(βQ i ∧ (dβQ i ) 2m+1 ), whose degrees are dim P and dim Q. Both factors are therefore nowhere zero, and αP i, βQ i are contact forms. Under the induced identification

$$
U \times \mathbb { R } _ { > 0 } ^ { 2 } \cong ( P \times \mathbb { R } _ { > 0 } ) \times ( Q \times \mathbb { R } _ { > 0 } ) ,
$$

where r is the coordinate of the first R>0 and s that of the second, the common distributions are ̂ E = T (P × R>0) and ̂ F = T (Q × R>0), and the two families of lifted forms are pulled back from these factors, where they read

$$
\Omega _ { i } ^ { P } = d \left ( \frac { r ^ { 2 } } { 2 } \alpha _ { i } ^ { P } \right ) , \quad \Omega _ { i } ^ { Q } = d \left ( \frac { s ^ { 2 } } { 2 } \beta _ { i } ^ { Q } \right ) .
$$

Theorem 3.4 gives hyper-Kähler structures (̂ gP, Ji) on P × R>0 and (̂ gQ, Ki) on Q × R>0, with fundamental forms ΩPi and ΩQi, and

$$
\widehat { g } = \widehat { g } _ { P } + \widehat { g } _ { Q } , \quad I _ { i } = J _ { i } \oplus K _ { i } .
$$

Since LRΩPi = 2ΩPi and LSΩQi = 2ΩQi, the computation at the beginning of the proof of Lemma 4.5 gives LRJi = 0 and LSKi = 0. Thus both factors are radially invariant hyper-Kähler symplectizations. □ Theorem 5.7. A normalized hyper contact pair (αi, βi)i=1,2,3 is locally, with its canonical metric, a Riemannian product

$$
( M , g ) = ( P ^ { 4 l + 3 } , g _ { P } ) \times ( Q ^ { 4 m + 3 } , g _ { Q } )
$$

of two 3-Sasakian manifolds, and αi, βi are the pullbacks of their respective contact forms. On the double symplectization,

$$
\widehat { g } = d r \otimes d r + r ^ { 2 } g _ { P } + d s \otimes d s + s ^ { 2 } g _ { Q } .
$$

Conversely, every such local product, with the forms globally defined, is a normalized hyper contact pair.

Proof. Let ̂ g be the canonical metric of the lifted hyper symplectic pair, and let g be its restriction to r = s = 1. Since the hyper contact pair is radially invariant, Theorem 5.6 applies: every point of M has a neighborhood

$$
U \cong P ^ { 4 l + 3 } \times Q ^ { 4 m + 3 }
$$

with αi = pr∗P αP i and βi = pr∗Q βQ i, and on (P × R>0) × (Q × R>0)

$$
\widehat { g } = \widehat { g } _ { P } + \widehat { g } _ { Q } ,
$$

where ̂ gP is reconstructed from the forms d(r2αP i /2) and ̂ gQ from the forms d(s2βQ i /2). The vector field R is tangent to the first factor and S to the second, and each is annihilated by the metric of the other factor. Hence the normalization (5.8) restricts to ̂ gP (R, ·) = r dr and ̂ gQ(S, ·) = s ds. Lemma 4.5, applied separately to the two factors, gives

$$
\widehat { g } _ { P } = d r \otimes d r + r ^ { 2 } g _ { P } , \quad \widehat { g } _ { Q } = d s \otimes d s + s ^ { 2 } g _ { Q } ,
$$

where (P, gP ) and (Q, gQ) are 3-Sasakian with defining contact forms αP i and βQ i, respectively. This proves (5.12), and restriction to r = s = 1 gives g = gP + gQ, which is (5.11).

Conversely, suppose that the globally defined forms are locally those of a product of two 3-Sasakian manifolds as in the statement. The form

$$
\alpha _ { i } \wedge ( d \alpha _ { i } ) ^ { 2 l + 1 } \wedge \beta _ { i } \wedge ( d \beta _ { i } ) ^ { 2 m + 1 }
$$

is a volume form on the product, being the exterior product of the contact volume forms of the two factors, and (dαi) 2l+2 = (dβi) 2m+2 = 0. Thus each (αi, βi) is a contact pair of type (2l + 1, 2m + 1). The cones of the two 3-Sasakian factors are hyper-Kähler, with metrics dr ⊗ dr + r2gP and ds ⊗ ds + s2gQ and fundamental forms d(r2αP i /2) and d(s2βQ i /2), respectively (see ). The converse part of Theorem 3.4 shows that these forms, pulled back to the product of the two cones, define a hyper symplectic pair with canonical metric (5.12) and fundamental forms (5.7). By Definition 5.2, the original pairs form a hyper contact pair. Their characteristic distributions C(αi) = T Q and C(βi) = T P do not depend on i, so Theorem 5.6 gives radial invariance. For any tangent vector V on the double symplectization,

$$
\widehat { g } ( R , V ) = d r ( R ) \, d r ( V ) = r \, d r ( V ) , \quad \widehat { g } ( S , V ) = d s ( S ) \, d s ( V ) = s \, d s ( V ) ,
$$

because the pullbacks of gP and gQ annihilate the radial vectors and ds(R) = dr(S) = 0. Hence the pair is normalized. Finally, the metric and the endomorphisms reconstructed from the forms are uniquely determined by them, so the local constructions agree on overlaps, and the conditions above hold globally. □ Proposition 5.8. Let (αi, βi)i=1,2,3 be a normalized hyper contact pair on M, with canonical metric g. Let Zi, Wi be the vector fields and Fi the endomorphisms of T M defined by

$$
g ( Z _ { i } , \cdot ) = \alpha _ { i } , \quad g ( W _ { i } , \cdot ) = \beta _ { i } , \quad g ( \cdot , F _ { i } \cdot ) = \frac { 1 } { 2 } \left ( d \alpha _ { i } + d \beta _ { i } \right ) .
$$

Then Zi, Wi are the Reeb fields of (αi, βi), the six fields Z1, Z2, Z3, W1, W2, W3 are orthonormal, and for every cyclic (i, j, k)

$$
F _ { i } ^ { 2 } = - \, I d + \alpha _ { i } \otimes Z _ { i } + \beta _ { i } \otimes W _ { i } ,
$$

$$
F _ { i } F _ { j } = F _ { k } + \alpha _ { j } \otimes Z _ { i } + \beta _ { j } \otimes W _ { i } ,
$$

$$
F _ { i } Z _ { j } = Z _ { k } , \quad F _ { i } W _ { j } = W _ { k } ,
$$

$$
d \alpha _ { i } + d \beta _ { i } = 2 g ( \cdot , F _ { i } \cdot ) .
$$

Moreover, for every cyclic (i, j, k),

$$
[ Z _ { i } , Z _ { j } ] = 2 Z _ { k } , \quad [ W _ { i } , W _ { j } ] = 2 W _ { k } ,
$$

and, for all a, b ∈ {1, 2, 3}, [Za, Wb] = 0. Furthermore, for every cyclic (i, j, k),

$$
\alpha _ { i } = \frac { 1 } { 2 } \iota _ { Z _ { j } } d \alpha _ { k } = - \frac { 1 } { 2 } \iota _ { Z _ { k } } d \alpha _ { j } , \quad \beta _ { i } = \frac { 1 } { 2 } \iota _ { W _ { j } } d \beta _ { k } = - \frac { 1 } { 2 } \iota _ { W _ { k } } d \beta _ { j } ,
$$

and, for all a, b ∈ {1, 2, 3},

$$
\iota _ { Z _ { a } } d \beta _ { b } = \iota _ { W _ { a } } d \alpha _ { b } = 0 .
$$

Finally, if πE, πF are the projections associated with T M = E ⊕ F, then

$$
( \nabla _ { X } F _ { i } ) Y = g ( \pi _ { \mathcal { E } } X , \pi _ { \mathcal { E } } Y ) Z _ { i } - \alpha _ { i } ( Y ) \pi _ { \mathcal { E } } X + g ( \pi _ { \mathcal { F } } X , \pi _ { \mathcal { F } } Y ) W _ { i } - \beta _ { i } ( Y ) \pi _ { \mathcal { F } } X .
$$

Proof. The tensors Zi, Wi, Fi are globally defined, since g is nondegenerate. Let (φPi, ξP i, αP i, gP ) and (φQi, ξQ i, βQ i, gQ) be the 3-Sasakian structures of the local factors in Theorem 5.7. Since g = gP + gQ, dαP i = 2gP (·, φPi ·) and dβQ i = 2gQ(·, φQi ·), the defining identities give the local expressions

$$
Z _ { i } = \xi _ { i } ^ { P } , \quad W _ { i } = \xi _ { i } ^ { Q } , \quad F _ { i } = \phi _ { i } ^ { P } \oplus \phi _ { i } ^ { Q } .
$$

Equivalently, on r = s = 1 these tensors are recovered from the hyper-Kähler structure of the double cone by

$$
Z _ { i } = - I _ { i } R , \quad W _ { i } = - I _ { i } S , \quad F _ { i } X = I _ { i } X - \alpha _ { i } ( X ) R - \beta _ { i } ( X ) S .
$$

Since αi comes from P and βi from Q, the fields ξP i, ξQ i satisfy the defining conditions of the Reeb fields of (αi, βi), so Zi, Wi are those Reeb fields. They are orthonormal because the ξP i are orthonormal in (P, gP ), the ξQ i are orthonormal in (Q, gQ), and the two factors are orthogonal. The common projector of the lifted hyper symplectic pair, given by Theorem 3.4, restricts on T M at r = s = 1 to πE, and the complementary projector restricts to πF.

The almost contact metric 3-structure identities on each factor give (5.13)-(5.15); for example, the tangential component of IiIjX = IkX is (5.14). Identity (5.16) holds by definition. The Sasakian identity ∇PX ξP i = -φPi X gives, as in the proof of Theorem 4.6, [ξP i, ξP j ] = -φPj ξP i + φPi ξP j = 2ξP k, and similarly on Q; this proves (5.17). Vector fields lifted from different factors commute, so [Za, Wb] = 0. The computation proving (4.23) in Theorem 4.6, carried out on each factor, gives (5.18). Identity (5.19) holds because dβb is pulled back from Q while Za is tangent to P, and dαb is pulled back from P while Wa is tangent to Q. Finally, the Levi-Civita connection of g = gP + gQ is the product connection; it preserves E and F, and applying (1.1) on each factor gives (5.20). □ We now use foliated bundles to construct compact examples for which the canonical local product decomposition does not extend to a global product. As we will see, a special phenomenon appears in the case of hyper contact pairs. Keeping the notation of Section 4, we have the following Proposition whose proof is similar to that of Proposition 4.8.

Proposition 5.9. Let (B4l+3, gB) and (F 4m+3, gF ) be 3-Sasakian manifolds, with contact forms αB i and βF i, and let ρ: π1(B) → Aut(F ) be a homomorphism. Then the forms pr∗1 α ~ B i and pr∗2 βF i on ~B × F, where α ~ B i is the pullback of αB i, descend to 1-forms αi, βi on M = ~B ×ρ F, and (αi, βi)i=1,2,3 is a normalized hyper contact pair. Its canonical metric is induced by g ~ B + gF. The distribution C(αi) is tangent to the fibres, and C(βi) is tangent to the foliation defined by the slices ~B × {y}. If B and F are compact, so is M.

Example 5.10. Let Γ ⊂ Sp(1) be a non-trivial finite subgroup, for instance a cyclic group Zk or a binary polyhedral group. Let Γ act on Hn+1 by left multiplication by q · Id, q ∈ Γ. This action lies in Sp(n + 1), and it is free on S4n+3: if qx = x with x ̸= 0, then q = 1. Take

$$
B = S ^ { 4 l + 3 } / \Gamma , \quad F = S ^ { 4 m + 3 } , \quad \rho \colon \Gamma \hookrightarrow S p ( 1 ) \subset S p ( m + 1 ) ,
$$

so that ~B = S4l+3 and π1(B) = Γ. By Proposition 5.9,

$$
M = ( S ^ { 4 l + 3 } \times S ^ { 4 m + 3 } ) / \Gamma , \quad q \cdot ( x , y ) = ( q x , q y ) ,
$$

is a compact manifold of dimension 4(l + m) + 6 with a normalized hyper contact pair. The smallest case is l = m = 0, which gives the six-dimensional manifolds (S3 × S3 )/Γ.

The splitting T M = E ⊕ F is not a global Riemannian product. Indeed, the leaf of E through [x, y] is the image of S4l+3 × {y}, and the leaf of F through [x′, y′ ] is the image of {x′} × S4m+3. They meet exactly at the points [qx′, y], q ∈ Γ, and these are pairwise distinct, because Γ acts freely on both spheres. Hence every leaf of E meets every leaf of F in exactly |Γ| > 1 points, whereas in a Riemannian product P × Q the leaves P × {y} and {x} × Q meet in one point.

Every compact connected manifold carrying a normalized hyper contact pair is a finite diagonal quotient of a product of compact simply connected 3-Sasakian manifolds.

Proposition 5.11. Let (αi, βi) be a normalized hyper contact pair on a compact connected manifold M, with canonical metric g. Then π1(M) is finite, and

$$
M \cong ( \tilde { P } \times \tilde { Q } ) / \Gamma , \quad \Gamma \cong \pi _ { 1 } ( M ) ,
$$

where ~ P and ~Q are compact simply connected 3-Sasakian manifolds and Γ is a finite subgroup of Aut( ~ P ) × Aut( ~Q) acting freely on ~ P × ~Q. The diffeomorphism identifies g with the metric induced by g ~ P + g ~ Q, and αi, βi with the forms induced by the contact forms of ~ P and of ~Q, respectively. If the projection Γ → Aut( ~ P ) is injective and its image ΓP acts freely on ~ P, then M is the foliated bundle ~ P ×ρ ~Q over ~ P /ΓP, where ρ is the second projection.

Proof. We proceed in several steps.

By Theorem 5.6, T M = E ⊕ F with E = C(βi) and F = C(αi) for every i. By Theorem 5.7, every point of M has a neighborhood U ∼ = P × Q on which g = gP + gQ, and E = T P and F = T Q. Thus E and F are g-orthogonal. The Levi-Civita connection of a Riemannian product is the product connection, which preserves the tangent bundles of the two factors.

Let π: ~ M → M be the universal covering, and let ~ g, ~αi, ~ βi be the pullbacks of g, αi, βi. All the local statements of Theorems 5.6 and 5.7 hold on ~ M, since π is a local isometry preserving the forms. In particular, T ~ M = ~ E ⊕ ~ F with ~ E = π∗E and ~ F = π∗F orthogonal and parallel. Since M is compact, g is complete, and so is ~ g. By the de Rham decomposition theorem, applied to the complete simply connected manifold ( ~ M, ~ g) and to the parallel orthogonal splitting ~ E ⊕ ~ F, there is an isometry

$$
\Phi \colon ( P \times \mathcal { Q } , \, g _ { \widetilde { P } } + g _ { \widetilde { Q } } ) \longrightarrow ( M , \widetilde { g } ) ,
$$

where ~ P and ~Q are leaves of ~ E and of ~ F, with their induced metrics, and dΦ maps T ~ P ⊕ 0 onto ~ E and 0 ⊕ T ~Q onto ~ F. We identify ~ M with ~ P × ~Q via Φ. The leaves of ~ E are the slices ~ P × {q}, the leaves of ~ F are the slices {p} × ~Q, and both factors are complete. Since π1( ~ M) = 1, both factors are simply connected.

Let X be a section of ~ F = C(~αi). Then ιX ~αi = 0 and ιXd~αi = 0, so LX ~αi = 0 by Cartan's formula. Hence ~αi is basic for the submersion pr ~ P: ~ P × ~Q → ~ P, whose fibres {p} × ~Q are connected. Thus ~αi = pr∗~ P ai, where ai = ι∗q ~αi for the inclusion ιq: ~ P → ~ P × {q}, and ai does not depend on q. In the same way, ~ βi = pr∗~ Q bi, with bi a 1-form on ~Q. Therefore ( ~ P, g ~ P ), with the forms ai, is 3-Sasakian of dimension 4l + 3 with contact forms ai. Likewise, ~Q is 3-Sasakian of dimension 4m + 3 with contact forms bi.

A 3-Sasakian manifold of dimension 4n + 3 is Einstein with Ric = (4n + 2)g (see ). Thus ~ P is complete with Ric ~ P = (4l + 2)g ~ P = (dim ~ P - 1)g ~ P, and 4l + 2 > 0. By Myers' theorem ~ P is compact, with diameter at most π. The same argument shows that ~Q is compact, and so is ~ M = ~ P × ~Q. Therefore π1(M) is finite.

Let Γ ∼= π1(M) be the group of deck transformations, and let γ ∈ Γ. Then γ is an isometry of ~ g with γ ∗ ~αi = ~αi and γ ∗ ~ βi = ~ βi, because these tensors are pulled back from M. Hence dγ preserves ~ E = C(~ βi) and ~ F = C(~αi), and γ maps leaves to leaves. Consequently, pr ~ Q ◦γ(p, q) depends only on q, and pr P ◦γ(p, q) depends only on p. Fixing (p0, q0) and setting ~

$$
f _ { P } ( p ) = \text {pr} _ { \widetilde { P } } \gamma ( p , q _ { 0 } ) , \quad f _ { Q } ( q ) = \text {pr} _ { \widetilde { Q } } \gamma ( p _ { 0 } , q ) ,
$$

we obtain smooth maps with γ = fP × fQ. Applying the same argument to γ-1 shows that fP and fQ are diffeomorphisms. Since dγ = dfP ⊕ dfQ is orthogonal for g ~ P + g ~ Q, both fP and fQ are isometries. Moreover,

$$
\text {pr} _ { \widetilde { P } } ^ { * } a _ { i } = \widetilde { \alpha } _ { i } = \gamma ^ { * } \widetilde { \alpha } _ { i } = \gamma ^ { * } \text {pr} _ { \widetilde { P } } ^ { * } a _ { i } = \text {pr} _ { \widetilde { P } } ^ { * } f _ { P } ^ { * } a _ { i } ,
$$

and pr ~ P is a surjective submersion, so f ∗ P ai = ai. Similarly f ∗Qbi = bi. Thus fP ∈ Aut( ~ P ) and fQ ∈ Aut( ~Q). The map γ ↦→ (fP, fQ) is an injective group homomorphism Γ → Aut( ~ P ) × Aut( ~Q), and its image acts freely on ~ P × ~Q. Finally, M = ~ M/Γ = ( ~ P × ~Q)/Γ, and g, αi, βi are the tensors induced by g ~ P + g ~ Q, pr∗~ P ai and pr∗~ Q bi.

Now assume that h: Γ → Aut( ~ P ), γ ↦→ fP, is injective and that its image ΓP acts freely on ~ P. The finite group ΓP acts freely by isometries preserving the ai. Hence B = ~ P /ΓP is a compact 3-Sasakian manifold. Its universal covering is ~ P → B, because ~ P is simply connected, and π1(B) ∼= ΓP. Let ρ = pr2 ◦h-1: ΓP → Aut( ~Q), so that h-1 (f) = f × ρ(f) for every f ∈ ΓP. Then the action of Γ on ~ P × ~Q is

$$
f \cdot ( p , q ) = ( f ( p ) , \rho ( f ) ( q ) ) , \quad f \in \Gamma _ { P } = \pi _ { 1 } ( B ) ,
$$

which is the action defining ~ P ×ρ ~Q. Thus M ∼= ~ P ×ρ ~Q, and by the previous arguments the hyper contact pair of M is the one given by Proposition 5.9. □ Remark 5.12. The finite-fundamental-group conclusion of Proposition 5.11 fails for normalized hyper contact-symplectic pairs. In Example 4.10 the fundamental group is Z4m, the suspension holonomy is infinite, and the leaves of F are noncompact. For normalized hyper contact pairs both local factors are 3-Sasakian and have positive Ricci curvature. For normalized hyper contact-symplectic pairs the second factor is hyper-Kähler and Ricci-flat.

AI Disclosure. Claude Opus 5.5 and ChatGPT-6 Astra were used in the preparation of this manuscript. All mathematical ideas and results are due to the authors, who take full responsibility for the mathematical content and the final text.
