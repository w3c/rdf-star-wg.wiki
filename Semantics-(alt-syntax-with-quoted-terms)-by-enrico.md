This document defines the formal syntax and model-theoretic semantics of the RDF-star variant where terms (i.e., IRIs, bnodes, literals, triples as terms) are fully transparent, unless they are quoted and therefore fully opaque.

### SYNTAX:
* A _RDF-star term_ (denoted by `r`) is an _IRI_, a _literal_, a _blank node_, a _RDF-star triple term_ as 3-tuple composed by a _RDF-star term_, an _IRI_, and a _RDF-star term_, and a _quoted RDF-star term_.
* A _RDF-star triple_ (denoted by `t`) is a 3-tuple composed by a _RDF-star term_, an _IRI_, and a _RDF-star term_.
* A _RDF-star graph_ (denoted by `g`) is a set of _RDF-star triples_.

`      graph ::= triple *                                         `<br/>
`     triple ::= ( term iri term )                                `<br/>
`       term ::= iri | literal | bnode | triple-term | quoted-term`<br/>
`triple-term ::= ( term iri term )                                `<br/>
`quoted-term ::= term                                             `

### SEMANTICS:
A RDF-star "enrico" interpretation `I` is a structure consisting of `(IR, IP, IS, IL, IT, ITL, IEXT)` such that:
* `(IR, IP, IS, IL, IEXT)` is a RDF 1.1 simple interpretation.
* `IT` is a (injective?) mapping from `IRxIPxIR` to `IR`.
* `ITL` is a (injective?) mapping from `strings` to `IR`.

`L` is a mapping from _RTD-star terms_ or _RDF-star triples_ to their canonical _N-Triples_ representation as _string_; when applied to a concrete syntax of _RTD-star terms_ or _RDF-star triples_ the mapping `L` preserves the blank node labels used in the concrete syntax whenever such labels exist.<br/>
`A` is a mapping from _blank nodes_ to `IR`.

Given `I` and `A`, `[I+A]` is a function defined over _RDF-star terms_ and _RDF-star triples_ as follows.

* `[I+A](r) = IL(r)`    if `r` is a _literal_
* `[I+A](r) = IS(r)`    if `r` is a _IRI_
* `[I+A](r) = A(r)`     if `r` is a _blank node_
* `[I+A](r) = IT(<[I+A](r.1),[I+A](r.2),[I+A](r.3)>)`          if `r` is a _RDF-star triple term_ 
* `[I+A](r) = ITL(L(r))`    if `r` is a _quoted RDF-star term_ 
<br/>

* `[I+A](t) = TRUE` if `<[I+A](t.1),[I+A](t.3)> ∈ IEXT(IS(t.2))`
* `[I+A](t) = FALSE`    otherwise
<br/>

* `[I+A](g) = TRUE`     iff  ` ∀ t ∈ g . [I+A](t) = TRUE`

<br/>

An interpretation `I` is called a _model_ for `g` if there exists `A` such that `[I+A](g) = TRUE`.

Entailment: `g ⊨ g'` iff `models(g) ⊆ models(g')`.

### Notation
Given a _n_-tuple `a`, we denote the _i_-th component of the tuple (for _i_=1...n) as `a.i`.