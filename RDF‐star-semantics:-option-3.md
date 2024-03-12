# RDF-star semantics (DRAFT 2024.03.12)

## ABSTRACT SYNTAX

    graph            ::= (triple)* 
    triple           ::= subject predicate object 
    subject          ::= iri | BlankNode | tripleTerm
    predicate        ::= iri 
    object           ::= iri | BlankNode | literal | tripleTerm
    tripleTerm       ::= triple
    iri              ::= ... | rdf:reifies | ...

#### Notes:
* RDF 1.1 syntax is the above without the _tripleTerm_ category.
* A _term_ is denoted by `r`, a _triple_ by `t`, and a _graph_ by `g`.
* Given a _triple_ `t`, we denote the subject, predicate, object of `t` as `t.s`, `t.p`, `t.o`, respectively.

## SEMANTICS

An RDF simple interpretation `I` is a structure <`IR`, `IP`, `IS`, `IL`, `IEXT`<span style="color:blue;">, `RE`</span>> consisting of:

1. A non-empty set `IR` of _resources_, called the domain or universe of `I`.
2. A set `IP`, called the set of _properties_ of `I`.
3. A mapping `IS` from IRIs into `IR ⋃ IP`, called the _interpretation_ of IRIs.
4. A partial mapping `IL` from _literal_ into `IR`, called the _interpretation_ of literals.
5. A mapping `IEXT` from `IP` into `2`<sup>`IR x IR`</sup>, called the _extension_ of properties.
6. ⏩ <span style="color:blue;">A mapping `RE` from `IR x IP x IR` into `IR`, called the _reification_ of triple terms.</span> ⏪

`A` is a mapping from _BlankNode_ to `IR`.

<p/>

Given `I` and `A`, the function `[I+A](.)` is defined over _terms_, _triples_, and _graphs_ as follows.

* `[I+A](r) = IS(r)`    &nbsp; if `r` is a _iri_
* `[I+A](r) = IL(r)`    &nbsp; if `r` is a _literal_
* ⏩ <span style="color:blue;">`[I+A](r) = RE([I+A](r.s), [I+A](r.p), [I+A](r.o))`    &nbsp; if `r` is a _tripleTerm_ </span> ⏪️
* `[I+A](r) = A(r)`     &nbsp; if `r` is a _BlankNode_

<p/>

* `[I+A](t) = TRUE` &nbsp; if and only if &nbsp; `<[I+A](t.s), [I+A](t.o)> ∈ IEXT([I+A](t.p))` <span style="color:red;">
  
* `[I+A](g) = TRUE` &nbsp; if and only if &nbsp; ` ∀ t ∈ g . [I+A](t) = TRUE`

An interpretation `I` is a _model_ of a graph `g` &nbsp; if and only if &nbsp; `∃ A . [I+A](g) = TRUE`.

The set of all models of a graph `g` is called `models(g)`.

Simple entailment: `g ⊨ g'` &nbsp; if and only if &nbsp; `models(g) ⊆ models(g')`.

#### Notes:
* RDF 1.1 semantics is the above without the parts within ⏩<span style="color:blue;">...</span>⏪ marks, involving the _tripleTerm_ category.

<p/><p/>

---
<div style="page-break-after: always;"></div>

# Best practice for reification, property graph edges, n-ary relations

We introduce a macro for _triple reification_, which, as we will see, captures the use cases for reification, labelled property graph edges, n-ary relations, provenance, annotations, events, modalities, etc.

The syntax is extended as follows.

    (...)
    subject           ::= iri | BlankNode | tripleTerm | tripleReification 
    object            ::= iri | BlankNode | literal | tripleTerm | tripleReification 
    tripleReification ::= identifier triple
    identifier        ::= iri | BlankNode  
    (...)

The macro for triple reification expands in the following way.

`X1 X2 ( identifier triple ) .` ➡️ `identifier rdf:reifies triple .` `X1 X2 identifier .` <br/>
`( identifier triple ) X3 X4 .` ➡️ `identifier rdf:reifies triple .` `identifier X3 X4 .`   

An RDF graph which does not contain any triple term nor any rdf:reifies triple but for the ones coming from the expansion of the macro for triple reification is called _reification well-formed_. As a consequence, the explicit grammar for _reification well-formed_ RDF graphs is the following.

    graph            ::= ( triple | ( ( (identifier_i rdf:reifies tripleTerm) | ( tripleTerm rdf:reifies identifier_i ) )
                                      ( (subject predicate identifier_i ) | ( identifier_i predicate object ) ) ) )*
    triple           ::= subject predicate object 
    subject          ::= iri | BlankNode
    predicate        ::= iri 
    object           ::= iri | BlankNode | literal
    tripleTerm       ::= triple
    identifier       ::= iri | BlankNode  
    iri              ::= any_iri_but_rdf:reifies

Any graph conforming the _upfront restricted abstract syntax_ is always _reification well-formed_ (NOTE: we need a stronger version of the _upfront restricted abstract syntax_ for this to hold).

(...)
