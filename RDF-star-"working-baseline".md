# RDF-star baseline (WORKING DRAFT 2024.08.08)

## ABSTRACT SYNTAX

    graph                 ::= triple*
    triple                ::= tripleStructure
    tripleStructure       ::= subject predicate object
    subject               ::= NoLiteralTerm
    predicate             ::= iri 
    object                ::= term
    NoLiteralAtomicTerm   ::= iri | BlankNode
    atomicTerm            ::= NoLiteralAtomicTerm | literal
    NoLiteralTerm         ::= NoLiteralAtomicTerm | tripleTerm
    term                  ::= NoLiteralTerm | literal
    tripleTerm            ::= tripleStructure

#### Notes:
* RDF 1.1 syntax is the above without the _tripleTerm_ category and its dependents.
* A _term_ is denoted by `r`, a _triple_ by `t`, and a _graph_ by `g`.
* Given a _triple structure_ `s`, we denote the subject, predicate, object of `s` as `s.s`, `s.p`, `s.o`, respectively.

## SIMPLE SEMANTICS

An RDF simple interpretation `I` is a structure <`IR`, `IP`, `IS`, `IL`, `IEXT`<span style="color:blue;">, `RE`</span>> consisting of:

1. A non-empty set `IR` of _resources_, called the domain or universe of `I`.
2. A set `IP`, called the set of _properties_ of `I`.
3. A mapping `IS` from IRIs into `IR ⋃ IP`, called the _interpretation_ of IRIs.
4. A partial mapping `IL` from _literal_ into `IR`, called the _interpretation_ of literals.
5. A mapping `IEXT` from `IP` into `2`<sup>`IR x IR`</sup>, called the _extension_ of properties.
6. ⏩ <span style="color:blue;">An injective function `RE` from `IR x IP x IR` into `IR`, called the _denotation_ of triple terms.</span> ⏪

`A` is a mapping from _BlankNode_ to `IR`.

<p/>

Given `I` and `A`, the function `[I+A](.)` is defined over _terms_, _triples_, and _graphs_, and the function `[[I+A]](.)` is defined over _terms_, as follows.

* `[I+A](r) = IS(r)`    &nbsp; if `r` is a _iri_
* `[I+A](r) = IL(r)`    &nbsp; if `r` is a _literal_
* ⏩ <span style="color:blue;">`[I+A](r) = RE([I+A](r.s), [I+A](r.p), [I+A](r.o))`    &nbsp; if `r` is a _tripleTerm_ </span> ⏪️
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
    triple                ::= tripleStructure
    tripleStructure       ::= ( subject predicate object ) | 
                              ( reifier rdf:reifies tripleTerm )
    subject               ::= noLiteralAtomicTerm
    predicate             ::= iri
    object                ::= atomicTerm
    noLiteralAtomicTerm   ::= iri | BlankNode
    atomicTerm            ::= noLiteralAtomicTerm | literal
    noLiteralTerm         ::= noLiteralAtomicTerm | tripleTerm
    term                  ::= noLiteralTerm | literal
    reifier               ::= subject  
    tripleTerm            ::= tripleStructure

#### Notes:
* Observe that RDF 1.1 is always well formed.

## RDF SEMANTICS

RDF semantics is defined over the _well formed_ fragment of RDF.<br/>
RDF semantics restricts interpretations as follows:

A _RDF interpretation_ `I` is a _RDF model_ of a graph `g` &nbsp; if and only if

* `∃ A . [I+A](g) = TRUE` &nbsp; and
* all the RDF 1.1 metamodelling stuff &nbsp; and
* all the RDF 1.1 axiomatic triples stuff &nbsp; and
* ⏩ <span style="color:blue;">metamodelling characterising reification </span> ⏪️ &nbsp; and 
* ⏩ <span style="color:blue;">axiomatic triples characterising reification </span> ⏪️

The set of all RDF models of a graph `g` is called `rdf-models(g)`.

RDF entailment: `g ⊨ g'` &nbsp; if and only if &nbsp; `rdf-models(g) ⊆ rdf-models(g')`.

#### Notes:
* RDF 1.1 RDF semantics is the above without the parts within ⏩<span style="color:blue;">...</span>⏪ marks.

## TURTLE SYNTAX

A triple term is represented in Turtle as follows:

    <<( s p o )>>

The following shortcut for a term (a _triple term reifier_) is added to Turtle, which can be used in arbitrary subject or object position:

    << e | s p o >>

which translates in Turtle as follows:

    << e | s p o >> p1 o1 .   ==>   e rdf:reifies <<( s p o )>> .  e p1 o1 .
    s1 o1 << e | s p o >> .   ==>   e rdf:reifies <<( s p o )>> .  s1 o1 e .
   

#### Notes:

* A Turtle graph with triple term reifiers and without triple terms is always well-formed, and a well-formed graph can always be expressed as a Turtle graph without triple terms but possibly with triple term reifiers.
