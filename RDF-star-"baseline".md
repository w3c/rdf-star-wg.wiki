# RDF-star "baseline" (DRAFT 2024.05.31)

## ABSTRACT SYNTAX

    graph                 ::= triple*
    triple                ::= subject predicate object
    subject               ::= NoLiteralTerm
    predicate             ::= iri 
    object                ::= term
    NoLiteralAtomicTerm   ::= iri | BlankNode
    atomicTerm            ::= NoLiteralAtomicTerm | literal
    NoLiteralTerm         ::= NoLiteralAtomicTerm | tripleTerm
    term                  ::= NoLiteralTerm | literal
    tripleTerm            ::= transparentTripleTerm | opaqueTripleTerm
    transparentTripleTerm ::= triple
    opaqueTripleTerm      ::= triple

#### Notes:
* RDF 1.1 syntax is the above without the _tripleTerm_ category and its dependents.
* A _term_ is denoted by `r`, a _triple_ by `t`, and a _graph_ by `g`.
* Given a _triple_ `t`, we denote the subject, predicate, object of `t` as `t.s`, `t.p`, `t.o`, respectively.

## SIMPLE SEMANTICS

An RDF simple interpretation `I` is a structure <`IR`, `IP`, `IS`, `IL`, `IEXT`<span style="color:blue;">, `RE`</span><span style="color:blue;">, `SRE`</span>> consisting of:

1. A non-empty set `IR` of _resources_, called the domain or universe of `I`.
2. A set `IP`, called the set of _properties_ of `I`.
3. A mapping `IS` from IRIs into `IR ⋃ IP`, called the _interpretation_ of IRIs.
4. A partial mapping `IL` from _literal_ into `IR`, called the _interpretation_ of literals.
5. A mapping `IEXT` from `IP` into `2`<sup>`IR x IR`</sup>, called the _extension_ of properties.
6. ⏩ <span style="color:blue;">An injective function `RE` from `IR x IP x IR` into `IR`, called the _denotation_ of transparent triple terms.</span> ⏪
7. ⏩ <span style="color:blue;">An injective function `SRE` from _opaqueTripleTerm_ into _literal_, called the _syntactic denotation_ of transparent triple terms.</span> ⏪ <br/>

`A` is a mapping from _BlankNode_ to `IR`.

<p/>

Given `I` and `A`, the function `[I+A](.)` is defined over _terms_, _triples_, and _graphs_ as follows.

* `[I+A](r) = IS(r)`    &nbsp; if `r` is a _iri_
* `[I+A](r) = IL(r)`    &nbsp; if `r` is a _literal_
* ⏩ <span style="color:blue;">`[I+A](r) = RE([I+A](r.s), [I+A](r.p), [I+A](r.o))`    &nbsp; if `r` is a _transparentTripleTerm_ </span> ⏪️
* ⏩ <span style="color:blue;">`[I+A](r) = IL(SRE(r))`    &nbsp; if `r` is a _opaqueTripleTerm_ </span> ⏪️
* `[I+A](r) = A(r)`     &nbsp; if `r` is a _BlankNode_

<p/>

* `[I+A](t) = TRUE` &nbsp; if and only if &nbsp; `<[I+A](t.s), [I+A](t.o)> ∈ IEXT([I+A](t.p))` <span style="color:red;">
  
* `[I+A](g) = TRUE` &nbsp; if and only if &nbsp; ` ∀ t ∈ g . [I+A](t) = TRUE`

A _simple interpretation_ `I` is a _model_ of a graph `g` &nbsp; if and only if &nbsp; `∃ A . [I+A](g) = TRUE`.

The set of all models of a graph `g` is called `models(g)`.

Simple entailment: `g ⊨ g'` &nbsp; if and only if &nbsp; `models(g) ⊆ models(g')`.

#### Notes:
* RDF 1.1 simple semantics is the above without the parts within ⏩<span style="color:blue;">...</span>⏪ marks.

## ABSTRACT SYNTAX OF WELL FORMED RDF

    graph                 ::= triple*
    triple                ::= ( subject predicate object ) | 
                              ( reifier rdf:reifies transparentTripleTerm ) |
                              ( opaqueTripleTerm rdf:hasAnnotation annotation )
    subject               ::= noLiteralAtomicTerm
    predicate             ::= iri_but_rdf:reifies_or_rdf:hasAnnotation 
    object                ::= atomicTerm
    noLiteralAtomicTerm   ::= iri | BlankNode
    atomicTerm            ::= noLiteralAtomicTerm | literal
    noLiteralTerm         ::= noLiteralAtomicTerm | tripleTerm
    term                  ::= noLiteralTerm | literal
    reifier               ::= subject  
    annotation            ::= object  
    tripleTerm            ::= transparentTripleTerm | opaqueTripleTerm
    transparentTripleTerm ::= triple
    opaqueTripleTerm      ::= triple

**Non context-free syntactic condition:** 
A graph can not have two triples with the same annotation and distinct opaque triple terms.

## RDF SEMANTICS

RDF semantics is defined over the _well formed_ fragment of RDF.<br/>
RDF semantics restricts interpretations as follows:

A _RDF interpretation_ `I` is a _RDF model_ of a graph `g` &nbsp; if and only if

* `∃ A . [I+A](g) = TRUE` &nbsp; and
* all the RDF 1.1 metamodelling crap &nbsp; and
* all the RDF 1.1 axiomatic triples crap &nbsp; ⏩ <span style="color:blue;">and</span>
* <span style="color:blue;">`∀ x1,x2,y . (x1,y) ∈ IEXT(IS(rdf:hasAnnotation)) ⋀ (x2,y) ∈ IEXT(IS(rdf:hasAnnotation)) → x1=x2` &nbsp; and </span>
* <span style="color:blue;">more metamodelling crap &nbsp; and </span>
* <span style="color:blue;">more axiomatic triples crap </span>⏪️

The set of all RDF models of a graph `g` is called `rdf-models(g)`.

RDF entailment: `g ⊨ g'` &nbsp; if and only if &nbsp; `rdf-models(g) ⊆ rdf-models(g')`.

#### Notes:
* RDF 1.1 RDF semantics is the above without the parts within ⏩<span style="color:blue;">...</span>⏪ marks.
* Observe that RDF 1.1 is always well formed.







