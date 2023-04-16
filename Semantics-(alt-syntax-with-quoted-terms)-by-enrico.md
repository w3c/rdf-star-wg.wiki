This document defines the formal syntax and model-theoretic semantics of the RDF-star variant where terms (i.e., IRIs, bnodes, literals, triples as terms) are fully transparent, unless they are quoted and therefore fully opaque.

### SYNTAX:
* A _RDF-star term_ (denoted by `r`) is an _IRI_, a _literal_, a _blank node_, and a _RDF-star triple term_ as 3-tuple composed by a _RDF-star term_ (but no _literal_) or a _quoted RDF-star term_, an _IRI_, and a _RDF-star term_ or a _quoted RDF-star term_.
* A _quoted RDF-star term_  (denoted by `q`) is the quoting of a _RDF-star term_.
* A _RDF-star triple_ (denoted by `t`) is a 3-tuple composed by a _RDF-star term_ (but no _literal_) or a _quoted RDF-star term_, an _IRI_, and a _RDF-star term_ or a _quoted RDF-star term_.
* A _RDF-star graph_ (denoted by `g`) is a set of _RDF-star triples_.

_graph ::= *(triple) <br/>_
_triple ::= (no-literal-term | quoted-term) iri (term | quoted-term) "."<br/>_
_no-literal-term ::= iri | bnode | triple-term<br/>_
_term ::= no-literal-term | literal<br/>_
_quoted-term ::= "%" term "%"_<br/>
_triple-term ::= "<<" (no-literal-term | quoted-term) iri (term | quoted-term) ">>"_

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
* `[I+A](r) = IT(<[I+A](r.1),[I+A](r.2),[I+A](r.3)>)`          if `r` is a _RDF-star triple term_ 
<br/>

* `[I+A](q) = ITL(L(q))`
<br/>

* `[I+A](t) = TRUE` if `<[I+A](t.1),[I+A](t.3)> ∈ IEXT(IS(t.2))`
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
% << :john :teaches :cs101 >> %  rdf:type   rdf-star:syntactic-triple ; 
                                 :recorded  "2021-07-07"^^xsd:date .
% << _:a :teaches :cs101 >> %    rdf:type   rdf-star:syntactic-triple ; 
                                 :recorded  "2021-07-07"^^xsd:date .
% << _:b :teaches :cs101 >> %    rdf:type   rdf-star:syntactic-triple ; 
                                 :recorded  "2021-07-07"^^xsd:date .
<< % _:c % :teaches :cs101 >>    rdf:type   rdf-star:syntactic-triple ; 
                                 :recorded  "2021-07-07"^^xsd:date .
```
**Semantic predication**
```
:john :teaches :cs101 .
<< :john :teaches :cs101 >>  rdf:type      :teaching ; 
                             dct:Location  dbr:Stanford_University .
```
**Modal predication**
```
<< :john :teaches :cs101 >> rdf:type      rdf-star:statement ; 
                            :believed_by  :employee22 .
```
**Modal + Syntactic predication**
```
_:teacher                           owl:same-as   :john .
<< % _:teacher % :teaches :cs101 >> rdf:type      rdf-star:statement ; 
                                    :believed_by  :employee22 .
```
