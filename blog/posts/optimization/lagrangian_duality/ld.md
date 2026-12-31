---
draft: false
title: "Lagrangian Duality is Actually a Two-Player Game"
description: "Lagrangian duality, and why a minimization problem is a min max problem, and its dual is a max min problem; how this can be viewed as a two-player game."
date: 2026-12-16
toc: true
hide-sidebar: true
tags: [optimization]
---

## Introduction

<figure>
<img src="assets/7th_seal_chess.jpeg" alt="A man plays a game of chess with Death itself." style="width:100%; display:block; margin:1.5em auto;">
<figcaption>*Figure 1*. *A man plays a game of chess with Death itself.* Still from *The Seventh Seal* (1957), dir. Ingmar Bergman.</figcaption>
</figure>

In this blog post, I will discuss a beautiful technique and perspective for solving constrained minimization problems, known as Lagrangian duality. It can be thought of as an extension of the [method of Lagrange Multipliers](https://en.wikipedia.org/wiki/Lagrange_multiplier) and the [Karush-Kuhn-Tucker Conditions](https://en.wikipedia.org/wiki/Karush%E2%80%93Kuhn%E2%80%93Tucker_conditions).

The general set up is that we wish to solve a problem of the following form: 
$$
\begin{align*}
&\text{minimize } J(v)\tag{P}\\
&\text{subject to } \vp_i(v)\le 0, \text{ for } i=1,\ldots, m
\end{align*}
$$
In broad strokes, the idea is as follows. We solve the primal problem (P) by solving another related problem, called the dual problem (D), by introducing the *Lagrangian* of problem (P). Then, we first solve an unconstrained minimization problem with respect to one variable of the Lagrangian, and then an (essentially) unconstrained maximization problem of that, and in certain cases, we recover a solution to (P). All of this is very vague, but the core idea is:

<div class="quote">A minimization problem can be naturally understood as a *min max* problem; there is an associated *max min* problem that is often easier to solve. Saddle points are precisely the min of one variable and the max of another: the *min max* and *max min* coincide. So, we should try to find saddle points of the right function.
</div>

## The Lagrangian and Saddle Points

Let $\Om$ be a subset of a normed vector space. Given the data of a function to be minimized $J:\Om\to\RR$, and a set $U = \{x\in\Om : \vp_i(x)\le 0\text{ for }i=1,\ldots, m\}$ defined by $m$ inequality constraints, we define:

<div class="definition">
<span class="definition-label">Definition.</span> The **Lagrangian** $L(v,\mu)$ associated with the functional $J$ and constraints $\vp_i$^[Note: equality constraints $\vp_j(v)=0$ are handled as two inequality constraints $\vp_j\le 0$ and $-\vp_j\le 0$  (equivalently, by allowing a multiplier $\mu_j\in\RR$ of arbitrary sign).] is the function $L: \Om \times \RR_{\ge 0}^m \to \RR$ given by $$L(v,\mu) = J(v) + \sum_{i=1}^m \mu_i \vp_i(v)$$
</div>

As alluded to in the introduction, it turns out that saddle points of the Lagrangian, specifically, are quite important for solving (P). To understand why, we first introduce the general notion of saddle point, and then prove a core proposition underlying the theory of Lagrangian duality.

<div class="definition">
<span class="definition-label">Definition.</span> Let $\Om$ and $M$^[Usually, $M$ is considered a set of "multipliers" or "prices", if you will, hence the notation. Typically, $M=\RR_{\ge 0}^m$.] be subsets of normed vector spaces, and $L:\Om\times M\to\RR$ a function defined on their product. A point $(u,\lambda)\in\Om\times M$ is a **saddle point** of the function $L$ if $u$ is a *minimum* of the function $L(\cdot, \lambda): \Om\to\RR$ given by $v\mapsto L(v,\lambda)$ for all $v\in \Om$ and $\lambda$ fixed, and $\lambda$ is a *maximum* of the function $L(u,\cdot): M\to\RR$ given by $\mu \mapsto L(u,\mu)$ for all $\mu\in M$ and $u$ fixed. Equivalently, $$ \sup_{\mu\in M}L(u,\mu) = L(u,\lambda) = \inf_{v\in \Om} L(v,\lambda)$$
</div>


The following proposition is extremely important, and has great implications for duality theory. It essentially says that at a saddle point, the ordering of $\inf$ and $\sup$ can be interchanged; as alluded to before, Lagrangian duality involves both a $\max\min$ problem (the dual problem) and a $\min\max$ problem (the primal). If these quantities can be claimed equal (as they can at a saddle point of the Lagrangian), then we can solve (P) by solving (D).

<div class="definition" id="prop-saddle">
<span class="definition-label">Proposition 1.</span> If $(u,\lambda)$ is a saddle point of a function $L:\Om\times M\to\RR$, then $$\sup_{\mu\in M}\inf_{v\in \Om} L(v,\mu) = L(u,\lambda) = \inf_{v\in \Om}\sup_{\mu \in M} L(v,\mu)$$
</div>
<div class="proof">
We'll provide the formal proof first, which is essentially a bunch of symbol-pushing and definition-chasing. First, let $\om\in\Om$ and $\rho\in M$. Then by definition of $\inf$ and $\sup$, we have
$$\inf_{v\in\Om} L(v,\rho) \le L(\om,\rho) \le \sup_{\mu \in M} L(\om, \mu)$$
Since the inequality
$$\inf_{v\in\Om} L(v,\rho) \le \sup_{\mu \in M} L(\om, \mu)\tag{*}$$
holds with no assumptions made on $\rho$, and the right-hand side is independent of $\rho$, this means that 
$$\sup_{\mu\in M}\inf_{v\in\Om} L(v,\mu) \le \sup_{\mu \in M} L(\om, \mu)$$
And similarly, the inequality $(*)$ holds with no assumptions made on $\om$, and the left-hand side is independent of $\om$, so it must be that
$$\sup_{\mu\in M}\inf_{v\in\Om} L(v,\mu) \le \inf_{v\in \Om}\sup_{\mu \in M} L(v, \mu)$$
Now, by the very definition of saddle point, we have
$$L(u,\lambda) = \sup_{\mu\in M} L(u,\mu) \ge \inf_{v\in \Om}\sup_{\mu\in M} L(v,\mu)$$
And
$$L(u,\lambda) = \inf_{v\in \Om} L(v, \lambda) \le \sup_{\mu\in M} \inf_{v\in \Om} L(v, \mu)$$
Or in other words,
$$\inf_{v\in \Om}\sup_{\mu\in M} L(v,\mu) \le L(u,\lambda) \le \sup_{\mu\in M} \inf_{v\in \Om} L(v, \mu)$$
which completes the proof.
</div>

### Why the Primal Problem is a Min Max Problem

Let us try to understand a bit why (P) is a $\min\max$ problem. Specifically, the claim is that 
$$\inf_{u\in \Om}\sup_{\mu\in M} L(u,\mu) = \inf J(u) \text{, subject to } u\in U$$
As a start, let us write out the left-hand side in full:
$$\inf_{u\in \Om}\sup_{\mu\in M} L(u,\mu) = \inf_{u\in \Om}\sup_{\mu\in M} \left(J(u) + \sum_{i=1}^m \mu_i\vp_i(u)\right)$$
Now, we examine just the $\sup$ term, based on whether $u$ belongs to $U$ or not. If $u$ is feasible, then $\vp_i(u)\le 0$, hence since $\mu\in \RR_{\ge0}^m$, the supremum
$$\sup_{\mu\in M} \left(J(u) + \sum_{i=1}^m \mu_i\vp_i(u)\right)$$
is attained when $\mu_i=0$ for all $i$, leaving us precisely with $J(u)$. On the other hand, if $u$ is infeasible, then $\vp_i(u) > 0$ for some $i$. By taking $\mu_i\to\infty$, we have $L(u,\mu)\to\infty$, and we see that in this case, the $\sup$ is equal to $+\infty$. To recap,
$$\sup_{\mu\in\RR_{\ge0}^m} L(u,\mu) = \begin{cases}J(u) &\text{if $u\in U$}\\ \infty &\text{otherwise} \end{cases}$$
It therefore follows that
$$\inf_{u\in U} J(u) = \inf_{u\in \Om}\sup_{\mu\in M} L(u,\mu)$$
and our constrained minimization problem has been recast as an essentially unconstrained $\min\max$ problem; the only constraint is that $\mu\in \RR^m_{\ge0}$. 

Thinking of the $\sum_{i=1}^m \mu_i\vp_i$ term as a "cost" or "penalty", we can think of the primal problem as assigning a penalty of $\infty$ whenever we are outside the feasible domain—the only solutions that can hope to attain even a finite cost, let alone the minimum cost, are those inside $U$.

## The Dual Problem

### The Dual Problem is a Max Min Problem

In light of [Proposition 1](#prop-saddle), we are led to make the following definition:

<div class="definition">
<span class="definition-label">Definition.</span> Given the minimization problem (P), the function $G: \RR^m_{\ge0}\to \RR\cup\{-\infty\}$ given by 
$$G(\mu) = \inf_{v\in\Om} L(v,\mu)$$
is called the **Lagrange dual function**. The **Lagrange dual problem**, denoted (D), is defined as
$$
\begin{align*}
&\text{maximize } G(\mu)\tag{D}\\
&\text{subject to } \mu\in\RR_{\ge0}^m
\end{align*}
$$
Here, $\mu$ is called the *dual variable*, and $\mu$ is said to be *dual feasible* if $G(\mu) > -\infty$. Finally, if $\lambda\in\RR^m_{\ge0}$ is a maximizer of $G$, then we call it a *dual optimal* or an *optimal Lagrange multiplier*.
</div>

Unpacking the definition of $G$ yields the Max Min formulation of (D), as promised:
$$
\begin{align*}
\textrm{(D)} = \sup_{\mu \in \RR_{\ge0}^m}\inf_{v\in \Om} L(v,\mu)
\end{align*}
$$

<div class="definition">
<span class="definition-label">Remark.</span> It is extremely important to note that $G$ is **concave**, whether or not $J$ and the $\vp_i$ are convex. This is because $G(\mu) = \inf_{v\in\Om} L(v,\mu)$ is the pointwise infimum of affine functions of $\mu$. This is a big reason why the dual problem is *usually easier to solve*.
</div>

### Duality Gap
Now that we have an easier problem (D) to solve, we should estimate how much information it gives us about the original problem we wanted to solve, (P). If $u\in U$ and $\mu\in\RR^m_{\ge0}$, then $\mu\ge 0$ and $\vp_i(u)\le 0$ for all $i$, therefore 
$$G(\mu) = \inf_{v\in\Om} L(v,\mu) \le L(u,\mu) = J(u) + \sum_{i=1}^m \mu_i\vp_i(u) \le J(u)$$
In particular, for every dual optimal $\lambda^*$ and every primal optimal $u^*$, we have 
$$G(\lambda^*) \le J(u^*).$$
If we denote the optimal value of the Primal Problem (P) by $p^* = \inf_{u\in U} J(u)$ and the optimal value of the Dual Problem (D) by $d^* = \sup_{\mu\in\RR_{\ge0}^m} G(\mu)$, then the above inequality implies that $d^*\le p^*$. Indeed, since the above inequality holds at all points, we can take the $\sup$ on the left and $\inf$ on the right to get
$$\sup_{\mu\in\RR_{\ge0}^m} G(\mu)\le \inf_{u\in U} J(u).$$
This inequality, $d^*\le p^*$, is known as **weak duality**. Note that this is in fact the first half of the proof of [Proposition 1](#prop-saddle), which holds for any $L$. The extent to which $d^*$ is smaller than $p^*$ is called the *duality gap*.

<div class="definition">
<span class="definition-label">Definition.</span> Given a primal problem $\min_u J(u)$, denoted (P), let $p^*$ denote the optimal value of (P), and $d^*$ the optimal value of the dual problem (D). Then the *duality gap* is defined as $$p^*-d^*\ge 0.$$
</div>

## Intuition for Duality Gap
We can think of solving the $\max\min$ and $\min\max$ problems involving the Lagrangian as a sort of *adversarial game*. Let's introduce the usual players, Alice and Bob. Alice gets to choose $v$, and wants to make $L(v,\mu)$ small, whereas Bob gets to choose $\mu\ge 0$, and wants to make $L(v,\mu)$ large. Thus, the difference between the $\max\min$ and $\min\max$ problems is *who goes first*.

To determine who goes first, we need to re-examine the dual function $G(\mu) = \inf_v L(v,\mu)$. The infimum over $v$ is computed with $\mu$ already fixed, i.e., Alice gets to respond to prices that Bob has already set. So the outer player goes first, and the second player gets to respond.

### Bob Goes First
Let's first consider $\sup_\mu \inf_vL(v,\mu)$: here, Alice goes second. So Bob has to choose $\mu$ first, or in essence he has to choose a set of penalties, which as described before, essentially say, "You can leave the feasible domain a bit, but violating each constraint comes with its own cost". Intuitively, this feels like a pretty easy game for Alice to win: Bob has to lock in his penalties beforehand, so she just needs to think a bit about how to choose $v$ to minimize $L(v,\mu)$. She's responding to Bob's choice, and has more information.

Note here that Alice does not actually need to choose a feasible point. Since she sees the weights beforehand, it is possible for her to notice something like, "If I step slightly past the boundary of constraint $i$, then I'll get $\vp_i > 0$", incurring a penalty set by Bob. But the decrease in $J$ she gets from this move is larger than the additional penalty, so it's still worth it. Sort of like paying a $\$200$ fine to win a $\$1,000$ prize.  

### Alice Goes First
Now consider $\inf_v \sup_\mu L(v,\mu)$: here, Alice goes first. She has to be very careful about her choice of $v$, since it has to be *robust* against all possible penalties Bob could set. So she needs a strategy for choosing $v$ that cannot be punished too much by Bob. Otherwise, he could potentially make $L(v,\mu)$ arbitrarily large by cleverly choosing a large positive coordinate for $\mu$.

For instance, suppose Alice chooses ahead of time some $v$ that breaks constraint $i$, so $\vp_i(v) > 0$. Then Bob can set $\mu_j=0$ for all $j\ne i$, and take $\mu_i\to +\infty$, thereby taking $L(v,\mu)\to +\infty$. Not good for Alice. So Alice needs to ensure that the $v$ she chooses satisfies $\vp_i(v)\le 0$ for all $i$. In other words, Alice is restricted to feasible points in the domain.

### Analysis
So now we understand why the $\max\min$ problem corresponds to Bob going first, and why the $\min\max$ problem corresponds to Alice going first. In this type of two-player game, it's always no worse to go second, since player 2 has additional information, but they don't need to use it: they could behave exactly as they would had they gone first, if they want.

Since Alice wants to minimize $L(v,\mu)$, and it is better for her to go second, this suggests that $\sup_\mu \inf_v L(v,\mu)\le \inf_v\sup_\mu L(v,\mu)$, or in other words, $d^* \le p^*$. What if it is equally good for Alice to go second as it is for her to go first? By symmetry, it must be equally good for Bob to go second as to go first. In other words, $L(u,\lambda)$ is already maximized with respect to $\lambda$ and minimized with respect to $u$; i.e., $(u,\lambda)$ is a saddle point of $L$. In totality, we've recovered essentially the converse of [Proposition 1](#prop-saddle), namely that equality of $\min\max$ and $\max\min$ implies saddle point (if both optima are actually reached).

## Strong Duality and Saddle Points
<div class="definition" id="prop-strong-duality">
<span class="definition-label">Proposition 2.</span> If $(u,\lambda)$ is a saddle point of the Lagrangian $L:\Om\times M\to\RR$ (with $M = \RR_{\ge 0}^m$), the following all hold:
$$
\begin{align}
&u \text{ is feasible and solves (P),}\\
&\lambda \text{ solves (D),}\\
&p^* = d^* = J(u) \quad\textbf{(strong duality)}, \nd\\
&\lambda_i\vp_i(u) = 0 \text{ for all } i \quad\textbf{(complementary slackness)}
\end{align}
$$
</div>
<div class="proof">

(1). By assumption, we have $\sup_\mu L(u,\mu) = L(u,\lambda) < \infty$, which [implies](#why-the-primal-problem-is-a-min-max-problem) that $u$ is feasible. This analysis had also yielded that $\sup_\mu L(v,\mu) = J(v)$ whenever $v$ is feasible. So, 
$$
\begin{align*}
J(u) &= \sup_\mu L(u,\mu)&\text{since $u$ is feasible}\\
&=L(u,\lambda)&\text{by definition of saddle point}\\
&=\inf_{v\in\Om} \sup_{\mu\in M} L(v,\mu)&\text{by Proposition 1}\\
&= \inf_{v\in U} J(v)&\text{by earlier observations}
\end{align*}
$$

(2). We have
$$
\begin{align*}
G(\lambda) &= \inf_{v\in\Om} L(v,\lambda)\\
&= L(u,\lambda) &\text{by definition of saddle point}\\
&= \sup_{\mu\in M}\inf_{v\in \Om}L(v,\mu) &\text{by Proposition 1}\\
&= d^*
\end{align*}
$$

(3). [Proposition 1](#prop-saddle) implies that $d^* = \sup_{\mu\in M}\inf_{v\in \Om}L(v,\mu) = \inf_{v\in\Om} \sup_{\mu\in M} L(v,\mu) = p^*$. And since $(u,\lambda)$ is a saddle point, these quantities are jointly equal to $L(u,\lambda) = J(u)$.

(4). Since $(u,\lambda)$ is a saddle point, then
$$J(u) + \sum_{i=1}^m \lambda_i\vp_i(u) = L(u,\lambda) \ge L(u,0) = J(u).$$
Simplifying gives
$$\sum_{i=1}^m \lambda_i\vp_i(u) \ge 0.$$
But, notice that each $\vp_i(u)\le 0$, and since $\lambda_i\ge 0$, then each summand $\lambda_i\vp_i(u)$ is non-positive. Therefore, $\sum_{i=1}^m \lambda_i\vp_i(u)\le 0$. These two in conjunction give $\sum_{i=1}^m \lambda_i\vp_i(u) = 0$^[Sometimes, condition (4) is written in terms of this sum equalling zero.], and since each summand is non-positive, it must be that each $\lambda_i\vp_i(u)=0$.
</div>

### When Does a Saddle Point Exist?
[Proposition 2](#prop-strong-duality) allows us to draw very strong conclusions from the existence of a saddle point of the Lagrangian. The question that remains is, "What conditions guarantee such a saddle point?". Since $L$ depends precisely on $J$ and the $\vp_i$, we should expect a condition on those functions. First, we introduce a useful way of characterizing the constraints.

<div class="definition">
<span class="definition-label">Definition.</span> Let $U\subset\Om\subset\RR^n$ be given by $U = \{x\in\Om : \vp_i(x)\le 0, \ 1\le i\le m\}$, where the functions $\vp_i:\Om\to\RR$ are convex. We say that the constraints satisfy **Slater's conditions** if the following conditions hold:

<ol>
<li> Either the constraints $\vp_i$ are affine for all $i=1,\ldots, m$ and $U\ne\varnothing$, or</li>
<li> There is some vector $v\in \Om$ such that the following conditions hold, for all $i$:</li>
<ol>
<li>$\vp_i(v)\le 0$.</li>
<li>If $\vp_i$ is not affine, then $\vp_i(v) < 0$. </li>
</ol>
</ol>
</div>
In other words, there must be a point such that all non-affine constraints are strictly satisfied. It is useful vocabulary to introduce Slater's condition, but for simplicity of the proof, we will actually assume that there is some $v'\in \Om$ such that $\vp_i(v') < 0$ for all $i$—this is the strict Slater's condition, which allows us to avoid handling affine constraints separately.

<div class="definition" id="thm-strong-duality">
<span class="definition-label">Theorem 1.</span> Assume $J$, $\Om$, and the $\vp_i$ are convex, and (strict) Slater's condition holds. If $u$ solves (P) and $p^*$ is finite, there is a $\lambda\ge 0$ such that $(u,\lambda)$ is a saddle point. Thus, an optimal multiplier $\lambda\ge0$ exists and $d^* = p^*$ holds.
</div>
<div class="proof">
The goal is to show that there is some $\lambda$ such that $G(\lambda) \ge p^*$; the proof rests on the [fact](https://en.wikipedia.org/wiki/Hyperplane_separation_theorem) that disjoint nonempty convex subsets of $\RR^n$ can be separated by a hyperplane.

Consider the following two subsets of $\RR^m\times\RR$:
$$
\begin{align*}
&A = \{(a,t): \exists v\in \Om \text{ with } \vp_i(v) \le a_i \fa i, J(v)\le t\}\\
&B = \{(0,t): t < p^*\}
\end{align*}
$$
$A$ is the set of pairs (constraint value, objective value) that can be achieved. For instance, for fixed $a = (a_1,\ldots, a_m)$, $A$ contains all points $(a,t)$ such that $t$ is a possible objective value when the $i$th constraint is violated by at most $a_i$. Under this perspective, a solution to (P) is the lowest point in $A$ among those pairs with $a\le 0$ ($a\le 0$ means $a_i\le 0$ for all $i$). Since $\Om$, $J$, and the $\vp_i$ are convex, then so is $A$.

On the other hand, $B$ is the set of objective values that are better than the optimal value $p^*$, taken at $a=0$ for the similar reasoning as in the previous paragraph. Just from this natural language description, it should be obvious that $A\cap B = \varnothing$. If there were a point $(0, t)\in A\cap B$, then there would exist $v^*\in\Om$ with $\vp_i(v^*)\le 0$ for all $i$, yet $J(v^*) \le t < p^*$, contradicting minimality of $p^*$. Clearly, $B$ is convex, and is non-empty since $p^*>-\infty$.

Since $A,B$ are nonempty disjoint convex sets, there exists a nonzero $(\lambda, \lambda_0)\in\RR^{m+1}$ and $\alpha\in\RR$ such that $\lambda\cdot a + \lambda_0t \ge \alpha$ for all $(a,t)\in A$, and $\lambda_0t\le \alpha$ for all $t<p^*$. Now, we claim that $\lambda\ge 0$ and $\lambda_0\ge 0$. The latter claim follows because if we had $\lambda_0 < 0$, we could simply take $t<p^*$ to $-\infty$ to contradict $\lambda_0t\le \alpha$ for all $t<p^*$.

As for the first claim, let us prove it coordinate by coordinate. Suppose $\lambda_1 < 0$ and fix any $(a,t)\in A$. Note that if $(a,t)\in A$, then by definition, so is $((a_1+k, \ldots, a_m),t)$ for any positive $k$. So if $\lambda_1<0$, then we can take $a_1+k\to\infty$ to contradict that $\lambda\cdot a + \lambda_0t\ge \alpha$ for all $(a,t)\in A$. Repeating the argument for the rest of the coordinates of $\lambda$ shows that $\lambda \ge 0$.

Now suppose to the contrary that $\lambda_0=0$. Then from $\lambda_0t\le \alpha$ at $\lambda_0=0$ we get $\alpha\ge 0$, hence $$\sum_{i=1}^m \lambda_i\vp_i(v)\ge \alpha\ge 0 \fa v\in \Om.$$
However, we had $\vp_i(v') < 0$ for all $i$. Since $(\lambda,\lambda_0)\ne 0$ and $\lambda_0=0$, we have $\lambda\ne 0$; combined with $\lambda \ge 0$, there is some $j$ with $\lambda_j > 0$, ergo $\sum_{i=1}^m \lambda_i\vp_i(v') < 0$; this is a contradiction. Thus, $\lambda_0\ne 0$, so indeed $\lambda_0>0$.

Since $\lambda_0 t \le \alpha$ for all $t < p^*$, taking the limit $t \to p^*$ gives $\lambda_0 p^* \le \alpha$. Moreover, for any $v\in\Om$, taking $a = (\vp_1(v),\ldots,\vp_m(v))$ and $t = J(v)$ gives $(a,t)\in A$, so the separating inequality yields
$$\lambda_0 J(v) + \sum_{i=1}^m \lambda_i \vp_i(v) \ge \alpha \ge \lambda_0 p^* \fa v\in \Om.$$
Finally, we can divide through by $\lambda_0 > 0$, renaming $\lambda := \lambda/\lambda_0$, to get 
$$L(v,\lambda) \ge p^* \fa v\in \Om$$
or in other words, $G(\lambda)\ge p^*$. Weak duality already gives $G(\lambda)\le d^*\le p^*$, so finally, $d^*=p^*$ and $\lambda$ is dual optimal, and the duality gap is zero.

Finally, let us show $(u,\lambda)$ is a saddle point. We have
$$G(\lambda) = J(u) \ge J(u) + \sum_{i=1}^m\lambda_i\vp_i(u) = L(u,\lambda) \ge G(\lambda).$$
So all of the inequalities are equalities, meaning $u$ minimizes $L(\cdot,\lambda)$, complementary slackness holds, and $\sup_{\mu\ge0} L(u,\mu) = J(u) = L(u,\lambda)$, since $u$ is feasible. Thus, $(u,\lambda)$ is a saddle point.
</div>

## Karush-Kuhn-Tucker
Let us assume further that $\Om=\RR^n$ and $J,\vp_1,\ldots,\vp_m$ are differentiable. Recall the four KKT conditions for a pair $(u,\lambda)$:

1. **Primal feasibility**: $\vp_i(u)\le 0$ for all $i$
2. **Dual feasibility**: $\lambda_i \ge 0$ for all $i$
3. **Complementary slackness**: $\lambda_i\vp_i(u) = 0$ for all $i$
4. **Stationarity**: $\nabla_v L(u,\lambda) = \nabla J(u) + \sum_{i=1}^m \lambda_i \nabla \vp_i(u)=0$.

If $(u,\lambda)$ is a saddle point of $L$, then [Proposition 2](#prop-strong-duality) gives (1), (2), and (3). By definition of saddle point, $u$ is an unconstrained minimizer of $v\mapsto L(v,\lambda)$ on $\RR^n$, so its gradient must vanish there, which gives (4). Combined with [Theorem 1](#thm-strong-duality), for differentiable convex problems satisfying Slater's condition, every primal solution $u$ admits a $\lambda\ge 0$ satisfying the KKT conditions.

Conversely, by essentially reversing the logic above, we can deduce that for convex problems, if $(u,\lambda)$ satisfies KKT, then it is a saddle point of $L$ as well, giving that $u$ is globally optimal for (P).

In other words, for differentiable convex problems, KKT is both necessary and sufficient for, i.e., equivalent to, being a saddle point of the Lagrangian.

## Examples

### Leveraging Strong Duality 
Let us consider the following problem, which entails finding the shortest vector in a half-space:
$$\min_{v\in \RR^n} \tfrac12\norm{v}^2 \text{ subject to } b - a\cdot v\le 0, \text{ where } a\in\RR^n\setminus\{0\}, b\in\RR$$
We'll look in a bit more detail than one perhaps normally would (e.g. on a homework assignment). First, note that $J$ and $\vp_1(v) = b - a\cdot v$ are convex, and strict Slater's condition holds (e.g., take $v' = \frac{b+1}{\norm{a}^2}a$), so strong duality is guaranteed. Next, we define the Lagrangian:
$$L(v,\mu) = \tfrac12\norm{v}^2 + \mu(b - a\cdot v), \text{ for } \mu\ge 0.$$
Minimizing over $v\in\RR^n$ is unconstrained, and yields the necessary and sufficient (since $L(\cdot,\mu)$ is convex) condition
$$0 = \nabla_v L(v,\mu) = v - \mu a \implies v = \mu a$$
This yields a simplified expression for the dual function:
$$G(\mu) = \tfrac12 \mu^2 \norm{a}^2 + \mu(b-\mu\norm{a}^2) = \mu b - \tfrac12\mu^2\norm{a}^2.$$
Solving the dual problem entails maximizing this quadratic over $\mu \ge 0$. Since it is concave, we can just set the derivative equal to $0$ to get $\lambda = \max(0, \frac{b}{\norm{a}^2})$ (where the $\max$ is to enforce $\mu\ge 0$), and we get $u = \lambda a$. Now, finally, we have the following cases:

- If $b\le 0$, then $0$ is already feasible. So $\lambda = 0, u = 0$, and we have $p^* = d^* = 0$.
- If $b > 0$, then $\lambda = \frac{b}{\norm{a}^2} > 0$, $u = \frac{b}{\norm{a}^2}a, p^*=d^* = \frac{b^2}{2\norm{a}^2}$.

Notice that in either case, we obtain as the minimizer the projection of $0$ onto the half-space, as expected.

### Nonzero Duality Gap
One way to make the duality gap positive is by taking a non-convex domain. So let $\Om = \{-1,1\}$, and consider the problem
$$\min_{v\in \Om} J(v) = v \text{ subject to } -v\le 0.$$
The primal problem has only one feasible point, i.e., $v=1$, thus $p^* = 1$. Note that $J$ and $\vp_1(v)=-v$ are linear and hence convex, and strict Slater's condition holds at $v'=1$, so the only hypothesis of [Theorem 1](#thm-strong-duality) that fails is convexity of $\Om$.

To solve the dual problem, first define the Lagrangian
$$L(v,\mu) = v - \mu v.$$
Then $$G(\mu) = \min_{v\in \{-1,1\}} L(v,\mu) = \min\left(\mu - 1, 1 - \mu\right) = -|1-\mu|.$$
Maximizing over $\mu \ge 0$ yields $d^* = 0 < 1 = p^*$, attained when $\mu=1$. So in this case, the duality gap is $1$.

## References
1. Jean Gallier and Jocelyn Quaintance, *Fundamentals of Optimization Theory with Applications to Machine Learning*.