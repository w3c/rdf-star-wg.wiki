# RDF-star semantics: option 3 <br/> (DRAFT 2024.02.20)

#### How to read
  * The following without the <span style="color:blue;">blue</span> parts (triple terms) and <span style="color:red;">red</span> parts (triple occurrences) is RDF 1.1.<br/>
  * The following with the <span style="color:blue;">blue</span> parts (triple terms) and without <span style="color:red;">red</span> parts (triple occurrences) is _option 3_.<br/>
  * The <span style="color:red;">red</span> parts (triple occurrences) introduce the direct semantics of the _tripleOccurrence_ macro. <br/>
  * The well-formedness condition guarantees the equivalence of `rdf:nameOf` triples in _option 3_ with the _tripleOccurrence_ macro.

([PDF with colors](https://github.com/w3c/rdf-star-wg/files/14334768/RDF-star.semantics-.option.3.pdf) - not always up-to-date)

## ABSTRACT SYNTAX:

    graph            ::= (triple)* 
    triple           ::= subject predicate object 
    subject          ::= iri | BlankNode | tripleTerm | tripleOccurrence 
    predicate        ::= iri 
    object           ::= term 
    term             ::= iri | BlankNode | literal | tripleTerm | tripleOccurrence 
    tripleTerm       ::= triple
    tripleOccurrence ::= identifier triple
    identifier       ::= iri | BlankNode  
    iri              ::= ... | rdf:nameOf | ...

#### Note:
A _term_ is denoted by `r`, a _triple_ by `t`, and a _graph_ by `g`.
Given a _tripleOccurrence_ `r`, we denote the identifier of `r` as `r.id`, the triple of `r` as `r.t`, and the subject, predicate, object of the triple in `r` as `r.s`, `r.p`, `r.o`, respectively.
Given a _triple_ `t`, we denote the subject, predicate, object of `t` as `t.s`, `t.p`, `t.o`, respectively.
RDF 1.1 syntax is the above without the _tripleTerm_ and _tripleOccurrence_ categories.

#### Proposed _reification well-formedness_ best practice
A _tripleTerm_ can only appear as an object of a `rdf:nameOf` triple, which can have only a _tripleTerm_ as object.

<div style="page-break-after: always;"></div>

## SEMANTICS:

An RDF simple interpretation `I` is a structure <`IR`, `IP`, `IS`, `IL`, `IEXT`, `IT`<span style="color:blue;">, `ID`</span>> consisting of:

1. A non-empty set `IR` of _resources_, called the domain or universe of `I`.
2. A set `IP`, called the set of _properties_ of `I`.
3. A mapping `IS` from IRIs into `IR ⋃ IP`, called the _interpretation_ of IRIs.
4. A partial mapping `IL` from _literal_ into `IR`, called the _interpretation_ of literals.
5. A mapping `IEXT` from `IP` into `2<sup>IR x IR</sup>`, called the _extension_ of properties.
6. <span style="color:blue;">A mapping `ID` from `(IR x IP x IR)` into `IR`, called the _description_ of triple terms.</span>

`A` is a mapping from _BlankNode_ to `IR`.

<p/>

Given `I` and `A`, the function `[I+A](.)` is defined over _terms_, _triples_, and _graphs_ as follows.

* `[I+A](r) = IS(r)`    &nbsp; if `r` is a _iri_
* `[I+A](r) = IL(r)`    &nbsp; if `r` is a _literal_
* <span style="color:blue;">`[I+A](r) = ID(<[I+A](r.s).[I+A](r.p),[I+A](r.o)>)`    &nbsp; if `r` is a _tripleTerm_ </span>
* <span style="color:red;">`[I+A](r) = [I+A](r.id)`    &nbsp; if `r` is a _tripleOccurrence_</span>
* `[I+A](r) = A(r)`     &nbsp; if `r` is a _BlankNode_

<p/>

* `[I+A](t) = TRUE` &nbsp; if and only if &nbsp; `<[I+A](t.s),[I+A](t.o)> ∈ IEXT([I+A](t.p))` <span style="color:red;"> and </span>
	* <span style="color:red;">`<[I+A](ts.id), [I+A](ts.t)> ∈ [I+A](rdf:nameOf)` <br/> if `t.s` is a _tripleOccurrence_ `ts`</span>
	* <span style="color:red;">`<[I+A](to.id), [I+A](to.t)> ∈ [I+A](rdf:nameOf)` <br/> if `t.o` is a _tripleOccurrence_ `to`</span>
  
* `[I+A](g) = TRUE` &nbsp; if and only if &nbsp; ` ∀ t ∈ g . [I+A](t) = TRUE`

An interpretation `I` is a _model_ of a graph `g` &nbsp; if and only if &nbsp; there exists `A` such that `[I+A](g) = TRUE`.<br/>
The set of all models of a graph `g` is called `models(g)`.

Simple entailment: `g ⊨ g'` &nbsp; if and only if &nbsp; `models(g) ⊆ models(g')`.