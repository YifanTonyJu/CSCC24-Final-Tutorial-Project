
# Introduction to the Untyped Lambda Calculus

---


- [Introduction to the Untyped Lambda Calculus](#introduction-to-the-untyped-lambda-calculus)
  - [1. Introduction](#1-introduction)
  - [2. Core Syntax of the Untyped Lambda Calculus](#2-core-syntax-of-the-untyped-lambda-calculus)
    - [2.1 Variables](#21-variables)
    - [2.2 Abstraction (Function Definition)](#22-abstraction-function-definition)
    - [2.3 Application (Function Call)](#23-application-function-call)
    - [2.4 Summary](#24-summary)
  - [3. Variables and Substitution](#3-variables-and-substitution)
    - [3.1 Free and Bound Variables](#31-free-and-bound-variables)
    - [3.2 Substitution](#32-substitution)
    - [3.3 Variable Capture](#33-variable-capture)
    - [3.4 Alpha conversion](#34-alpha-conversion)
    - [3.5 De Bruijn Indices](#35-de-bruijn-indices)
  - [4. Evaluation and Beta Reduction](#4-evaluation-and-beta-reduction)
    - [4.1 Beta Reduction](#41-beta-reduction)
    - [4.2 Evaluation Strategies](#42-evaluation-strategies)
      - [1. Full Beta Reduction](#1-full-beta-reduction)
      - [2. Normal Order](#2-normal-order)
      - [3. Call-by-Name](#3-call-by-name)
      - [4. Call-by-Need (Lazy Evaluation)](#4-call-by-need-lazy-evaluation)
      - [5. Call-by-Value](#5-call-by-value)
      - [Additional Examples (Lazy Evaluation Insight)](#additional-examples-lazy-evaluation-insight)
  - [5. Conclusion](#5-conclusion)
  - [6. References](#6-references)

---

## 1. Introduction

In CSCC24, we learn that different programming paradigms describe computation in different ways. In imperative languages, programs are sequences of statements, and execution of which changes the state step by step. In functional languages, programs are sets of expressions, and execution is the process of evaluating these expressions.

This idea suggests that we can understand computation by focusing on functions and evaluation. In fact, many programming languages can be explained by formulating them as a tiny core calculus that captures their essential mechanisms (Pierce, 2002).

One such core system is the **lambda calculus**, introduced by Alonzo Church in the 1930s (Wikipedia, 2026). In the lambda calculus, all computation is expressed using only function definition and function application (Pierce, 2002). Despite its simplicity, the lambda calculus is powerful enough to describe any computation that modern programming languages can perform, a result related to the Church–Turing thesis.

In this lesson, we study the untyped lambda calculus and see how it provides a simple but precise foundation for understanding programming languages.

---

## 2. Core Syntax of the Untyped Lambda Calculus

The lambda calculus has a very simple syntax. In the lambda calculus, every term can be built from three forms: variables, abstractions, and applications (Pierce, 2002).

### 2.1 Variables

A variable is the simplest form of a term. It represents a value or input.

Examples:
- $x$
- $y$
- $z$
- $cscc24$

Variables by themselves do not perform computation. They only serve as placeholders that will later be replaced during evaluation.

Note that a variable should be a single identifier. An expression like $x\ y$ is not a variable but an application of function $x$ to argument $y$.

---

### 2.2 Abstraction (Function Definition)

An abstraction defines a function. It has the form:

$$
\lambda x.\ t
$$

where $x$ is the parameter of this function, and $t$ is the body of the function.

Examples:
- $\lambda x.\ x$
(the identity function, returns its input)

In Haskell, it can be written as:
```haskell
\x -> x
```

- $\lambda x.\ x\ x$
  (a function that applies $x$ to itself)

In Haskell, it can be written as:
```haskell
\x -> x x
```
However, this expression is not valid in standard Haskell. This is because Haskell is a typed language, and the expression $x\ x$ would need $x$ to be both a function and its own argument at the same time, which leads to a type inconsistency. In contrast, this expression is valid for the untyped lambda calculus.


Abstraction is how we represent function definitions in the lambda calculus. It corresponds directly to function definitions in programming languages such as Racket or Haskell.




---

### 2.3 Application (Function Call)

Application represents applying a function to an argument. It has the form:

$$
t_1\ t_2
$$

This means “apply function $t_1$ to argument $t_2$”.

Examples:
- $(\lambda x.\ x)\ y$
  : applies the identity function to $y$

  Evaluation:
  $$
  (\lambda x.\ x)\ y \rightarrow y
  $$


- $(\lambda x.\ x\ x)\ (\lambda x.\ x)$
  : applies a self-call function to identity function

  Evaluation:
  $$
  (\lambda x.\ x\ x)\ (\lambda x.\ x)
  \rightarrow (\lambda x.\ x)\ (\lambda x.\ x)
  \rightarrow \lambda x.\ x
  $$

- $(\lambda x.\ \lambda y.\ x)\ a\ b$
  : a function that returns its first argument

  Evaluation:
  $$
  (\lambda x.\ \lambda y.\ x)\ a\ b
  \rightarrow (\lambda y.\ a)\ b
  \rightarrow a
  $$

- $(\lambda x.\ \lambda y.\ y)\ a\ b$
  : a function that returns its second argument

  Evaluation:
  $$
  (\lambda x.\ \lambda y.\ y)\ a\ b
  \rightarrow (\lambda y.\ y)\ b
  \rightarrow b
  $$

- I think this is funny so I brought this in:$(\lambda x.\ x\ x)\ (\lambda x.\ x\ x)$
Evaluation:
  $$
  (\lambda x.\ x\ x)\ (\lambda x.\ x\ x)
  \rightarrow (\lambda x.\ x\ x)\ (\lambda x.\ x\ x)
  \rightarrow \cdots
  $$
  This expression does not terminate, as it keeps reducing to itself.


Application is the only way computation happens in the lambda calculus. Each step of computation applies a function to an argument and simplifies the expression. Complex expressions can be evaluated step by step, although some expressions may not terminate.

---

### 2.4 Summary

These three forms are enough to express all computations:

- Variables: placeholders for values
- Abstractions: define functions
- Applications: drive computation

Even though the syntax is simple, it forms a complete model of computation.

From a structural perspective, lambda terms are defined recursively: a term is either a variable, an abstraction, or an application built from smaller terms. This is similar to recursive type definitions in languages such as Haskell, where data structures are defined by specifying how complex values are constructed from simpler ones.

This connection highlights that lambda calculus is not only a model of computation, but also an example of a recursively defined structure that can be analyzed using structural reasoning.

## 3. Variables and Substitution

In the lambda calculus, variables play an important role in determining how expressions are evaluated. In particular, we must carefully distinguish between **free variables** and **bound variables**, and understand how **substitution** works (Pierce, 2002).

### 3.1 Free and Bound Variables

A variable is **bound** if it is introduced by a $\lambda$ (lambda) abstraction, which acts as a **binder** for that variable. Otherwise, the variable is **free** (Pierce, 2002).

Examples:
- $\lambda x.\ x$
  - $\lambda x$ is the binder for $x$, so $x$ is bound.

- $\lambda y.\ x\ y$
  - $\lambda y$ is the binder for $y$, so $y$ is bound, but $x$ is free.

- $\lambda x.\ \lambda y.\ x\ y$
  - $\lambda x$ binds $x$, and $\lambda y$ binds $y$.
  - both variables are bound, so there are no free variables.

- $\lambda x.\ \lambda y.\ x\ y\ z$
  - $x$ and $y$ are bound.
  - $z$ is free.

- $(\lambda x.\ \lambda y.\ x)\ y$
  - $x$ is bound.
  - the argument $y$ is free, since the scope of $\lambda y$ is limited to $\lambda y.\ x$.

- $(\lambda x.\ \lambda x.\ x)\ x$
  - The inner $x$ is bound.
  - the outer argument $x$ is free, since the scope of both $\lambda x$ only limited within $(\lambda x.\ \lambda x.\ x)$.

- $(\lambda x.\ y) (\lambda y.\ x)$
  - both $x$ and $y$ are free.



We can formally describe free variables using a function $\mathrm{FV}(t)$,
which returns the set of free variables in a term $t$ (Pierce, 2002). This function can be defined recursively based on the structure of terms (Pierce, 2002):

- $\mathrm{FV}(x) = \{x\}$

- $\mathrm{FV}(\lambda x.\ t_1) = \mathrm{FV}(t_1) \setminus \{x\}$

- $\mathrm{FV}(t_1\ t_2) = \mathrm{FV}(t_1) \cup \mathrm{FV}(t_2)$

This definition follows the structure of lambda calculus terms and is an example of **structural recursion**. Similar ideas appear in programming languages such as Haskell, where functions are defined by recursively processing the structure of data.

Examples:
- $\mathrm{FV}(x\ y) = \{x, y\}$

- $\mathrm{FV}(\lambda y.\ x\ y) = \{x\}$
  - $y$ is bound, but $x$ is free

- $\mathrm{FV}(\lambda x.\ \lambda y.\ x\ y) = \emptyset$
  - both $x$ and $y$ are bound by their respective abstractions
  - $\lambda x$ binds $x$, and $\lambda y$ binds $y$, so there are no free variables

- $\mathrm{FV}(\lambda x.\ \lambda y.\ x\ y\ z) = \{z\}$
  - $x$ is bound by $\lambda x$, $y$ is bound by $\lambda y$, only $z$ is free
- $\mathrm{FV}((\lambda x.\ \lambda y.\ x)\ y) = \{y\}$
  - $x$ is bound by $\lambda x.$, but the $y$ is free.


- $\mathrm{FV}((\lambda x.\ x)\ x) = \{x\}$
  - the $\lambda x$ binds only the inner $x$, the outer $x$ is free.

- $\mathrm{FV}((\lambda x.\ y)\ (\lambda y.\ x)) = \{x, y\}$
  - in $\lambda x.\ y$, $y$ is free; in $\lambda y.\ x$, $x$ is free



The **scope** of a binder (such as $\lambda x$) is the part of the expression where the variable it introduces is bound (Pierce, 2002).

This notion is similar to variable scope in programming languages such as Racket. For example, in a `let` expression, a variable is bound within the body of the expression in which it is introduced. In both cases, a binder defines where a variable is visible and can be used.

- Recall that in Racket:
```Racket
(define counter
  (let ([count 0])
    ;this body "bound" count
    (lambda ()
      (set! count (+ count 1))
      count))
      ;not here)
```


A term with no free variables is said to be **closed**. Closed terms are also called **combinators** (Pierce, 2002). For example, $\lambda x.\ x$ is closed, while $\lambda x.\ x\ y$ is not closed because $y$ is free.

Free variables can be considered as external inputs to the expression, while bound variables are local to a function.

---

### 3.2 Substitution

Substitution replaces a variable with a term. It is written as:

$$
[x \mapsto s]\ t
$$

This denotes the result of replacing all **free occurrences** of $x$ in $t$ with the term $s$.

Substitution is a fundamental operation in the lambda calculus and must be defined carefully to preserve the meaning of expressions.

Formally, substitution is defined by cases as follows (Pierce, 2002):

- $[x \mapsto s]\ x = s$

- $[x \mapsto s]\ y = y \quad \text{if } y \neq x$

- $[x \mapsto s]\ (\lambda y.\ t_1) =
  \begin{cases}
    \lambda y.\ t_1 & \text{if } y = x \\
    \lambda y.\ ([x \mapsto s]\ t_1) & \text{if } y \neq x \text{ and } y \notin \mathrm{FV}(s)
  \end{cases}
$


- $[x \mapsto s]\ (t_1\ t_2) = ([x \mapsto s]\ t_1)\ ([x \mapsto s]\ t_2)$

In particular, substitution **only affects free occurrences** of variables; bound variables are not replaced (Pierce, 2002). You may notice that we didn't discuss situation in which $[x \mapsto s]\ (\lambda y.\ t_1), y \neq x$ and $y \in {FV}(s)$. If we simply substitute in every free occurrence variable with a term, this would be problematic.

Examples:

- $[x \mapsto y]\ x$
  $\rightarrow y$
  - The term is just the variable $x$. Directly replace it by $y$.

  
- $[x \mapsto y]\ (x\ z)$
  $\rightarrow y\ z$
  - The term is an application. We substitute in both parts:
    - replace $x$ with $y$
    - leave $z$ unchanged ($z$ is not $x$)

  - So the result is $y\ z$.
- $[x \mapsto y]\ (\lambda x.\ x)$
  $\rightarrow \lambda x.\ x$

  - The variable $x$ inside the abstraction is bound by $\lambda x$.
  - Substitution only affects free variables, so the bound $x$ here is not replaced.

- $[x \mapsto a]\ (x\ (x\ b))$
  $\rightarrow a\ (a\ b)$
  - Replace both occurrences of $x$ with $a$.

- $[x \mapsto \lambda z.\ z]\ (x\ y)$
$\rightarrow (\lambda z.\ z)\ y$
  - Replace variable $x$ with a function $\lambda z .\ z$


- $[x \mapsto y\ z]\ (\lambda y.\ x\ y)$
  - This substitution requires special care, since it may lead to a conflict between free and bound variables. This issue will be discussed in the next section.

---

### 3.3 Variable Capture

A naive substitution can change the meaning of an expression. This problem is known as **variable capture** (Pierce, 2002).

It occurs when a variable that is free in the substituted term becomes accidentally bound by a $\lambda$ abstraction (Pierce, 2002).

Example:
- $[x \mapsto y]\ (\lambda y.\ x)$
  $\rightarrow \lambda y.\ y \quad \text{(incorrect due to variable capture)}$

In this case, the variable $y$, which is free in the substituted term, becomes bound by the binder $\lambda y$. As a result, the meaning of the expression changes.

Another example:
- $[x \mapsto y\ z]\ (\lambda y.\ x\ y)$
  $\rightarrow \text{invalid (would cause variable capture)}$

This substitution is not valid under the current definition, because it would introduce a conflict between free and bound variables.

To avoid this problem, substitution must be carefully defined so that variable capture does not occur.

---

### 3.4 Alpha conversion

To avoid variable capture, we can rename bound variables in a lambda expression (Pierce, 2002). This process is called **alpha conversion**, and it is based on the idea of **alpha equivalence** (Wikipedia, 2026).

Two lambda terms are said to be **alpha-equivalent** if they differ only in the names of their bound variables (Wikipedia, 2026). In other words, the specific names of bound variables do not affect the meaning of an expression.

Example:
- $\lambda x.\ \lambda y.\ x\ y \ \equiv \ \lambda w.\ \lambda y.\ w\ y \ \equiv \ \lambda w.\ \lambda z.\ w\ z$

These terms are considered interchangeable, because they have the same structure and behavior, even though the bound variable names are different.

Using alpha conversion, we can safely perform substitution without causing variable capture.

Example:
- $[x \mapsto y]\ (\lambda y.\ x)$
  - first rename: $\lambda y.\ x \ \equiv \ \lambda z.\ x$
  - then substitute: $[x \mapsto y]\ (\lambda z.\ x) = \lambda z.\ y$
- $[x \mapsto y\ z]\ (\lambda y.\ x\ y)$
  - first rename: $\lambda y.\ x\ y \ \equiv \ \lambda w.\ x\ w$
  - then substitute: $[x \mapsto y\ z]\ (\lambda w.\ x\ w) = \lambda w.\ (y\ z)\ w$

This avoids variable capture, since the free variable $y$ is no longer affected by the binder.

In general, we adopt the convention that lambda terms that differ only in the names of bound variables are interchangeable in all contexts (Pierce, 2002).

After introducing variable capture and alpha conversion, we can now give the complete definition of substitution.
- $[x \mapsto s]\ x = s$

- $[x \mapsto s]\ y = y \quad \text{if } y \neq x$

- $[x \mapsto s]\ (t_1\ t_2) = ([x \mapsto s]\ t_1)\ ([x \mapsto s]\ t_2)$

- $[x \mapsto s]\ (\lambda y.\ t_1) =
  \begin{cases}
    \lambda y.\ t_1 & \text{if } y = x \\
    \lambda y.\ ([x \mapsto s]\ t_1) & \text{if } y \neq x \text{ and } y \notin \mathrm{FV}(s) \\
    \lambda y'.\ ([x \mapsto s]\ ([y \mapsto y']t_1)) & \text{if } y \neq x \text{ and } y \in \mathrm{FV}(s)
  \end{cases}
$

where $y'$ is a fresh variable that does not appear in $t_1$ or $s$ to avoid variable capture.


---
### 3.5 De Bruijn Indices

Another way to avoid variable capture is to eliminate variable names entirely. This is done using **De Bruijn indices**, a nameless representation of lambda terms (Brandl).

In this representation, variables are replaced by natural numbers that point directly to their corresponding binders. More precisely, a number $k$ represents the variable bound by the $k$-th enclosing $\lambda$ abstraction (Brandl).

Intuitively, lambda abstractions can be seen as forming nested layers. To determine the index of a variable, we count how many layers we must move outward to reach its binder: the nearest binder corresponds to $0$, the next outer binder to $1$, and so on.

In addition to bound variables, free variables can also be represented using indices. Unlike bound variables, whose indices depend only on the distance to their binders, the representation of free variables depends on their position in the term and the surrounding context. One way to assign such indices is to take into account both their position in a left-to-right traversal and the number of enclosing binders, ensuring that free variables remain distinguishable from bound ones (Brandl).


Examples:

- $\lambda x.\ x \quad \rightarrow \quad \lambda.\ 0$
  - The variable $x$ is bound by the nearest $\lambda x$, there are 0 binders between the occurrence and its binder, thus the index is 0.

- $\lambda x.\ \lambda y.\ y \quad \rightarrow \quad \lambda.\ \lambda.\ 0$
  - The variable $y$ is bound by the nearest $\lambda y$, and there are 0 binders between its occurrence and its binder, therefore the index is 0. Also $x$ does not appear in the body.

- $\lambda x.\ \lambda y.\ x \quad \rightarrow \quad \lambda.\ \lambda.\ 1$
  - The variable $x$ is bound by the outer $\lambda x$, there is 1 binder $\lambda y$ between the occurrence and binder, so the index is 1.

- $\lambda x.\ (x\ z) \quad \rightarrow \quad \lambda.\ (0\ 1)$
  - The variable $x$ is bound. According to the definition, its De Bruijn index is the number of binders between its occurrence and its closest binder $\lambda x$. There are no binders between them, so its index is $0$.
  - The variable $z$ is free. Its index is computed as $j + n_B$, where $j$ is its position in a left-to-right scan and $n_B$ is the number of enclosing binders at its occurrence. Here, $z$ appears in position $j = 0$ among free variables and is under one binder ($\lambda x$), so its index is $0 + 1 = 1$.

- $z\ (\lambda x.\ \lambda y.\ x\ (y\ z)) \quad \rightarrow \quad 0\ (\lambda.\ \lambda.\ 1\ (0\ 2))$
  - The outer occurrence of $z$ is free. It is the first free variable encountered, so $j = 0$, and it is not under any binder ($n_B = 0$). Hence, its index is $0 + 0 = 0$.
  - Inside the abstraction, the variable $x$ is bound by the outer $\lambda x$. There is one binder ($\lambda y$) between its occurrence and its binder, so its index is $1$.
  - The variable $y$ is bound by the nearest $\lambda y$, with no binders between its occurrence and its binder, so its index is $0$.
  - The inner occurrence of $z$ is free. It is the same free variable as before, so its position is still $j = 0$. However, it is now under two enclosing binders ($\lambda x$ and $\lambda y$), so $n_B = 2$. Therefore, its index is $0 + 2 = 2$.

The main advantage of De Bruijn indices is that they give a consistent way to represent lambda terms: terms that differ only in the names of bound variables become exactly the same. As a result, problems such as variable capture and the need for alpha conversion are avoided (Brandl).

Moreover, substitution becomes structurally simpler, since it no longer depends on variable names.

---

## 4. Evaluation and Beta Reduction

In the lambda calculus, computation is performed by applying functions to arguments. This process is formalized using **beta reduction**, which replaces the parameter of a function with its argument (Pierce, 2002).

### 4.1 Beta Reduction

Each step of computation in the lambda calculus consists of rewriting an application whose left-hand component is a lambda abstraction, by substituting the argument for the bound variable in the body of the abstraction (Pierce, 2002).

A term of the form $(\lambda x.\ t_1)\ t_2$ is called a **redex** (reducible expression) (Pierce, 2002). Beta reduction rewrites this term as (Pierce, 2002):

$$
(\lambda x.\ t_1)\ t_2 \ \rightarrow \ [x \mapsto t_2]\ t_1
$$

This rule is called **beta reduction**, and the substitution $[x \mapsto t_2]\ t_1$ replaces all free occurrences of $x$ in $t_1$ with $t_2$ (Pierce, 2002).

Examples:

- $(\lambda x.\ x)\ y$  
  $\rightarrow [x \mapsto y]\ x$  
  $\rightarrow y$

- $(\lambda x.\ x\ (\lambda x.\ x))\ (u\ r)$  
  $\rightarrow [x \mapsto u\ r]\ (x\ (\lambda x.\ x))$  
  $\rightarrow (u\ r)\ (\lambda x.\ x)$


- $(\lambda x.\ \lambda y.\ x)\ y$  

  - Naively:
  $\rightarrow [x \mapsto y]\  \lambda y.\ x \rightarrow \lambda y.\ y \text{ (incorrect due to variable capture)}$

  - Correct:
  $\rightarrow [x \mapsto y]\  \lambda y'.\ x \rightarrow \lambda y'.\ y$

  - Alpha conversion is required to avoid variable capture.

- $(\lambda f.\ f\ f)\ (\lambda x.\ x)$  
  $\rightarrow [f \mapsto \lambda x.x]\ f\ f$  
  $\rightarrow (\lambda x.\ x)\ (\lambda x.\ x)$  
  $\rightarrow [x \mapsto \lambda x.x]\ x$  
  $\rightarrow \lambda x.\ x$

---

### 4.2 Evaluation Strategies

When a lambda term contains multiple redexes, an **evaluation strategy** determines which redex is reduced first (Pierce, 2002).

Consider the term

$$
(\lambda x.\ \lambda y.\ x)\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z)\ (\lambda w.\ w)
$$

Below, we compare different evaluation strategies.

---

#### 1. Full Beta Reduction

Under full beta reduction, any redex may be reduced at any time (Pierce, 2002).

Step 1:
$$
(\lambda x.\ \lambda y.\ x)\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z)\ (\lambda w.\ w)
\;\rightarrow\;
(\lambda x.\ \lambda y.\ x)\ (\lambda z.\ (\lambda x.\ x))\ (\lambda w.\ w)
$$

Step 2:
$$
(\lambda x.\ \lambda y.\ x)\ (\lambda z.\ \lambda x.\ x)\ (\lambda w.\ w)
\;\rightarrow\;
(\lambda y.\ (\lambda z.\ \lambda x.\ x))\ (\lambda w.\ w)
$$

Step 3:
$$
(\lambda y.\ (\lambda z.\ \lambda x.\ x))\ (\lambda w.\ w)
\;\rightarrow\;
\lambda z.\ \lambda x.\ x
$$

---

#### 2. Normal Order

Under normal order, we always reduce the leftmost, outermost redex first (Pierce, 2002).

Step 1:
$$
(\lambda x.\ \lambda y.\ x)\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z)\ (\lambda w.\ w)
\;\rightarrow\;
(\lambda y.\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z))\ (\lambda w.\ w)
$$

Step 2:
$$
(\lambda y.\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z))\ (\lambda w.\ w)
\;\rightarrow\;
\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z
$$

Step 3:
$$
\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z
\;\rightarrow\;
\lambda z.\ \lambda x.\ x
$$

---

#### 3. Call-by-Name

Call-by-name is similar to normal order, but it does not reduce inside lambda abstractions (Pierce, 2002).

Step 1:
$$
(\lambda x.\ \lambda y.\ x)\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z)\ (\lambda w.\ w)
\;\rightarrow\;
(\lambda y.\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z))\ (\lambda w.\ w)
$$

Step 2:
$$
(\lambda y.\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z))\ (\lambda w.\ w)
\;\rightarrow\;
\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z
$$

Evaluation stops here.

---

#### 4. Call-by-Need (Lazy Evaluation)

Call-by-need is a lazy evaluation strategy in which arguments are evaluated only when needed and shared to avoid repeated computation (Wikipedia, 2026).

Step 1:
$$
(\lambda x.\ \lambda y.\ x)\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z)\ (\lambda w.\ w)
\;\rightarrow\;
(\lambda y.\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z))\ (\lambda w.\ w)
$$

Step 2:
$$
(\lambda y.\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z))\ (\lambda w.\ w)
\;\rightarrow\;
\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z
$$

Evaluation stops here.

As in call-by-name, evaluation stops here. In call-by-need, the argument would only be evaluated if it is actually required, and any computed result would be shared if used multiple times. In this example, however, the argument is not used more than once, so no additional evaluation is performed. This corresponds closely to **lazy evaluation in Haskell**, where expressions are evaluated only when their values are needed.

---

#### 5. Call-by-Value

Under call-by-value, the argument must be evaluated first before applying the function (Pierce, 2002).

Step 1:
$$
(\lambda x.\ \lambda y.\ x)\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z)\ (\lambda w.\ w)
$$

The argument
$$
\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z
$$
is already a lambda abstraction (a value), so no further evaluation is required.

Step 2:
$$
(\lambda x.\ \lambda y.\ x)\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z)\ (\lambda w.\ w)
\;\rightarrow\;
(\lambda y.\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z))\ (\lambda w.\ w)
$$

Step 3:
$$
(\lambda y.\ (\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z))\ (\lambda w.\ w)
\;\rightarrow\;
\lambda z.\ (\lambda y.\ \lambda x.\ x)\ z
$$

Evaluation stops here.

---

#### Additional Examples (Lazy Evaluation Insight)

We compare two examples to illustrate when lazy evaluation avoids computation and when evaluation is required.

---

**Example 1 (Argument is NOT evaluated)**

Consider the term

$$
(\lambda x.\ \lambda y.\ y)\ ((\lambda z.\ z\ z)(\lambda z.\ z\ z))\ (\lambda w.\ w)
$$

Under lazy evaluation (call-by-need), arguments are evaluated only when their values are required.

Step 1:
$$
(\lambda x.\ \lambda y.\ y)\ ((\lambda z.\ z\ z)(\lambda z.\ z\ z))
\;\rightarrow\;
\lambda y.\ y
$$

Here, the argument
$$
(\lambda z.\ z\ z)(\lambda z.\ z\ z)
$$
is not evaluated, since the function $\lambda x.\ \lambda y.\ y$ does not use its parameter $x$.

Step 2:
$$
(\lambda y.\ y)\ (\lambda w.\ w)
\;\rightarrow\;
\lambda w.\ w
$$

This example shows that under lazy evaluation, unnecessary computations can be avoided. Even though the argument contains a non-terminating expression, it is never evaluated.

---

**Example 2 (Argument MUST be evaluated)**

Consider the term

$$
(\lambda x.\ x\ x)\ ((\lambda z.\ z)\ w)
$$

Step 1:
$$
(\lambda x.\ x\ x)\ ((\lambda z.\ z)\ w)
\;\rightarrow\;
((\lambda z.\ z)\ w)\ ((\lambda z.\ z)\ w)
$$

At this point, the argument appears in function position and must be evaluated to determine how the computation proceeds.

Step 2:
$$
(\lambda z.\ z)\ w \;\rightarrow\; w
$$

Since the argument is used twice, call-by-need evaluates it once and shares the result.

Step 3:
$$
w\ w
$$

This example shows that lazy evaluation does not avoid all computation. When the value of an argument is required, evaluation must occur.

---

These examples show that under lazy evaluation, unnecessary computations can often be avoided. In particular, even when an argument contains a non-terminating expression, it may never be evaluated if it is not used.

However, when the value of an argument is actually required—such as when it appears in function position—evaluation must occur in order for the computation to proceed.

This behavior corresponds closely to lazy evaluation in languages such as Haskell, where expressions are evaluated only when their values are needed.

Overall, these examples demonstrate that evaluation strategies can significantly affect how computation proceeds, and even whether a term terminates.

## 5. Conclusion

The lambda calculus provides a simple yet powerful model of computation based entirely on functions and evaluation. Despite its minimal syntax, it is expressive enough to represent all computable functions.

In this lesson, we explored how lambda terms are constructed and how computation is carried out through substitution and beta reduction. We also examined how different evaluation strategies affect the behavior of programs, including whether they terminate.

These ideas form the theoretical foundation of many modern programming languages. In particular, the connection between call-by-need and lazy evaluation illustrates how concepts from the lambda calculus are directly applied in languages such as Haskell.

## 6. References

- Pierce, B. C. (2002). *Types and Programming Languages*. MIT Press.
- Brandl, H. *Simulation of Lambda Terms in Lambda Calculus*.
- Wikipedia contributors. (2026). *Lambda calculus*. Retrieved from https://en.wikipedia.org/wiki/Lambda_calculus