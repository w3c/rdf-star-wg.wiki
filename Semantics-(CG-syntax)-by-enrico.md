This document defines the formal syntax and model-theoretic semantics of the RDF-star Final Community Group Report, but with the assumption that the default predication over quoted triples is purely syntactic (i.e., fully opaque), and the TEP predication is purely semantic (i.e., fully transparent).

### SYNTAX:
* A _RDF-star term_ (denoted by `r`) is an _IRI_, a _literal_, a _blank node_ or a _quoted RDF-star triple term_ as 3-tuple composed by a _RDF-star term_ (but no _literal_), an _IRI_, and a _RDF-star term_.
* A _RDF-star triple_ (denoted by `t`) is a 3-tuple composed by a _RDF-star term_ (but no _literal_), an _IRI_, and a _RDF-star term_.
* A _RDF-star graph_ (denoted by `g`) is a set of _RDF-star triples_.

_graph ::= *(triple) <br/>_
_triple ::= no-literal-term iri term "."<br/>_
_no-literal-term ::= iri | bnode | quoted-triple-term<br/>_
_term ::= no-literal-term | literal<br/>_
_quoted-triple-term::= "<<" no-literal-term iri term ">>"<br/>_

### SEMANTICS:
A RDF-star "enrico" interpretation `I` is a structure consisting of `(IR, IP, IS, IL, IT, ITL, L, IEXT)` such that:
* `(IR, IP, IS, IL, IEXT)` is a RDF 1.1 simple interpretation.
* `IT` is a (injective?) mapping from `IRxIPxIR` to `IR`.
* `ITL` is a (injective?) mapping from `strings` to `IR`.
* `L` is a mapping from _RDF-star terms_ or _RDF-star triples_ in a concrete syntax to their N-Triples representation as _string_ conforming to the canonical form grammar of N-Triples,
  * \[strong flavour\]: the mapping preserves the blank node labels used in the concrete syntax, but if some blank nodes labels are missing in the concrete syntax then in their place fresh labels are consistently used in the N-Triples representation.
  * \[weak flavour\]: the mapping does not consider the blank node labels used in the concrete syntax; fresh blank nodes labels are consistently used in the N-Triples representation.

`A` is a mapping from _blank nodes_ to `IR`.

Given `I` and `A`, `[I+A]` is a function defined over _RDF-star terms_ and _RDF-star triples_ as follows.

* `[I+A](r) = IL(r)`    if `r` is a _literal_
* `[I+A](r) = IS(r)`    if `r` is a _IRI_
* `[I+A](r) = A(r)`     if `r` is a _blank node_
* `[I+A](r) = IT(<[I+A](r.1),[I+A](r.2),[I+A](r.3)>)`    if `r` is a _quoted RDF-star triple_ 
<br/>

* `[I+A](t) = TRUE` if<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;`<IS(t.2),IS(rdf-star:TEP)> ∈ IEXT(IS(rdf:type))` and<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;`<[I+A](t.1),[I+A](t.3)> ∈ IEXT(IS(t.2))`
* `[I+A](t) = TRUE` if<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;`<IS(t.2),IS(rdf-star:TEP)> ∉ IEXT(IS(rdf:type))` and<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;if `t.1` is a _quoted RDF-star triple_ 
     and `t.3` is a _quoted RDF-star triple_:<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<ITL(L(t.1)),ITL(L(t.3))> ∈ IEXT(IS(t.2))`<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;else if `t.1` is a _quoted RDF-star triple_ and
     `t.3` is not a _quoted RDF-star triple_:<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<ITL(L(t.1)),[I+A](t.3)> ∈ IEXT(IS(t.2))`<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;else if `t.1` is not a _quoted RDF-star triple_ and
                                  `t.3` is a _quoted RDF-star triple_:<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<[I+A](t.1),ITL(L(t.3))> ∈ IEXT(IS(t.2))`<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;else:
                          `<[I+A](t.1),[I+A](t.3)> ∈ IEXT(IS(t.2))`
* `[I+A](t) = FALSE`    otherwise
<br/>

* `[I+A](g) = TRUE`     iff  ` ∀ t ∈ g . [I+A](t) = TRUE`

<br/>

An interpretation `I` is called a _model_ for `g` if there exists `A` such that `[I+A](g) = TRUE`.

Entailment: `g ⊨ g'` iff `models(g) ⊆ models(g')`.

### NOTATION
Given a _n_-tuple `a`, we denote the _i_-th component of the tuple (for _i_=1...n) as `a.i`.

### EXAMPLE
**Syntactic predication**
```
<< :john :teaches :cs101 >>  rdf:type   rdf-star:syntactic-triple ;
                             :recorded  "2021-07-07"^^xsd:date .
```

**Semantic predication**
```
:john                        :teaches      :cs101 .
<< :john :teaches :cs101 >>  rdf:type      :teaching ; 
                             dct:Location  dbr:Stanford_University .
dct:Location                 rdf:type      rdf-star:TransparencyEnablingProperty .
rdf:type                     rdf:type      rdf-star:TransparencyEnablingProperty .
```

**Modal predication**
```
<< :john :teaches :cs101 >>  rdf:type      rdf-star:statement ; 
                             :believed_by  :employee22 .
:believed-by                 rdf:type      rdf-star:TransparencyEnablingProperty .
rdf:type                     rdf:type      rdf-star:TransparencyEnablingProperty .
```