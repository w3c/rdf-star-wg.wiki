# RDF-star liberal baseline (2025.01.08)

## ABSTRACT SYNTAX

    graph                 ::= triple*
    triple                ::= tripleStructure
    tripleStructure       ::= subject predicate object
    subject               ::= NoLiteralTerm
    predicate             ::= iri 
    object                ::= term
    NoLiteralTerm         ::= NoLiteralAtomicTerm | tripleTerm
    NoLiteralAtomicTerm   ::= iri | BlankNode
    tripleTerm            ::= tripleStructure
    term                  ::= NoLiteralTerm | literal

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
6. ⏩ <span style="color:blue;">A partial injective mapping `RE` from `IR x IP x IR` into `IR`, called the _interpretation_ of triple terms.</span> ⏪

`A` is a mapping from _BlankNode_ to `IR`.

<p/>

Given `I` and `A`, the function `[I+A](.)` is defined over _terms_, _triples_, and _graphs_ as follows.

* `[I+A](r) = IS(r)`    &nbsp; if `r` is a _iri_
* `[I+A](r) = IL(r)`    &nbsp; if `r` is a _literal_
* ⏩ <span style="color:blue;">`[I+A](r) = RE([I+A](r.s), [I+A](r.p), [I+A](r.o))`    &nbsp; if `r` is a _tripleTerm_ </span> ⏪️
* `[I+A](r) = A(r)`     &nbsp; if `r` is a _BlankNode_

<p/>

* `[I+A](t) = TRUE` &nbsp; if and only if &nbsp; `<[I+A](t.s), [I+A](t.o)> ∈ IEXT([I+A](t.p))`
  
* `[I+A](g) = TRUE` &nbsp; if and only if &nbsp; ` ∀ t ∈ g . [I+A](t) = TRUE`

A _simple interpretation_ `I` is a _model_ of a graph `g` &nbsp; if and only if &nbsp; `∃ A . [I+A](g) = TRUE`.

The set of all models of a graph `g` is called `models(g)`.

Simple entailment: `g ⊨ g'` &nbsp; if and only if &nbsp; `models(g) ⊆ models(g')`.

#### Notes:
* RDF 1.1 simple semantics is the above without the parts within ⏩<span style="color:blue;">...</span>⏪ marks.


## RDF(S) SEMANTICS

⏩<span style="color:blue;"> RDF(S) Interpretations add the following new IRIs with the namespace prefix rdf and rdfs: `rdf:reifies`, `rdfs:Proposition`. </span>⏪️

RDF(S) semantics restricts the function `[I+A](.)` only with the following additional _metamodelling_ conditions:

<!-- 
#### Option 1 (shallow metamodelling)
* ⏩ <span style="color:blue;">
`<[I+A](r), [I+A](rdfs:Proposition)> ∈ IEXT([I+A](rdf:type))` <br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if `r is a triple term and ∃ x,y . (<x,[I+A](r)> ∈ IEXT(y)) ⋁ (<[I+A](r),x> ∈ IEXT(y))` <br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; or if `∃ x . <x,[I+A](r)> ∈ IEXT([I+A](rdf:reifies))`
</span> ⏪️

#### Option 2 (true metamodelling) -->
* ⏩ <span style="color:blue;">
`<r, [I+A](rdf:Property)> ∈ IEXT([I+A](rdf:type))` <br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if `∃ x,y,z . RE(x,r,z)=y`
</span> ⏪️
* ⏩ <span style="color:blue;">
`<r, [I+A](rdfs:Resource)> ∈ IEXT([I+A](rdf:type))` <br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if `r ∈ range(RE)` or <br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if `∃ x,y,z . RE(x,z,r)=y` or <br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if `∃ x,y,z . RE(r,z,x)=y`
</span> ⏪️
* ⏩ <span style="color:blue;">
`<r, [I+A](rdfs:Proposition)> ∈ IEXT([I+A](rdf:type))` <br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if `r ∈ range(RE)` or <br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if `∃ x,y . RE(x,[I+A](rdf:reifies),r)=y`
</span> ⏪️


A _RDF(S) interpretation_ `I` is a _RDF(S) model_ of a graph `g` &nbsp; if and only if &nbsp; `∃ A . [I+A](g) = TRUE`.

The set of all RDF(S) models of a graph `g` is called `rdf-models(g)`.

RDF(S) entailment: `g ⊨ g'` &nbsp; if and only if &nbsp; `rdf-models(g) ⊆ rdf-models(g')`.

#### ⏩ <span style="color:blue;">Additional metamodelling sound and complete entailment patterns (informative):</span> ⏪

| | if S contains | then S RDF(S) entails |
| --- | --- | --- |
| ***reif0*** | sss aaa ooo</span> | aaa <span style="color:red;">rdf:type rdf:Property</span> . <br/> sss <span style="color:red;">rdf:type rdfs:Resource</span> . <br/> ooo <span style="color:red;">rdf:type rdfs:Resource</span> . |
| ***reif1*** | sss aaa <span style="color:red;"><<(xxx yyy zzz)>></span> | <span style="color:red;"><<(xxx yyy zzz)>> rdf:type rdfs:Proposition</span> . <br/> yyy <span style="color:red;">rdf:type rdf:Property</span> . <br/> xxx <span style="color:red;">rdf:type rdfs:Resource</span> . <br/> zzz <span style="color:red;">rdf:type rdfs:Resource</span> . |
| ***reif2*** | <span style="color:red;"><<(xxx yyy zzz)>></span> aaa ooo | <span style="color:red;"><<(xxx yyy zzz)>> rdf:type rdfs:Proposition</span> . <br/> yyy <span style="color:red;">rdf:type rdf:Property</span> . <br/> xxx <span style="color:red;">rdf:type rdfs:Resource</span> . <br/> zzz <span style="color:red;">rdf:type rdfs:Resource</span> . |
| ***reif3*** | sss <span style="color:red;">rdf:reifies</span> ooo | ooo <span style="color:red;">rdf:type rdfs:Proposition</span> . |

#### Notes:
* RDF 1.1 RDF semantics is the above without the parts within ⏩<span style="color:blue;">...</span>⏪ marks.
* The above entailment pattern are valid only for generalised RDF; for RDF, we have to use a restricted set of sound and incomplete entailment patterns.


## BEST PRACTICE (informative)

The RDF-concepts and RDF-primer documents should be conveying the right message 😊, namely reification is sanctioned only if it makes use of the property `rdf:reifies` or any of its subproperties; the subject of `rdf:reifies` is called a reifier and the object is called a proposition.


<!-- 
The [RDF 1.2 Concepts and Abstract Syntax](https://w3c.github.io/rdf-concepts/spec/) document should be weakened or expanded, to reflect that we can use alternative reification properties:

|RDF 1.2 Concepts and Abstract Syntax|
| :-----------------------------------|
| _In order to capture reification, every [triple](https://w3c.github.io/rdf-concepts/spec/#dfn-rdf-triple) with a [triple term](https://w3c.github.io/rdf-concepts/spec/#dfn-triple-term) as its object MUST use http://www.w3.org/1999/02/22-rdf-syntax-ns#reifies (rdf:reifies) or any subproperties of it as its [predicate](https://w3c.github.io/rdf-concepts/spec/#dfn-predicate). In order to capture reification, every [triple](https://w3c.github.io/rdf-concepts/spec/#dfn-rdf-triple) whose [object](https://w3c.github.io/rdf-concepts/spec/#dfn-object) is not a [triple term](https://w3c.github.io/rdf-concepts/spec/#dfn-triple-term) SHOULD NOT use http://www.w3.org/1999/02/22-rdf-syntax-ns#reifies (rdf:reifies) as its [predicate](https://w3c.github.io/rdf-concepts/spec/#dfn-predicate)._ |
 -->

## TURTLE SYNTAX (informative)

A triple term is represented in Turtle as follows:

    <<( s p o )>>

The following *temporary* shortcut for a term (a _triple term reifier_) is added to Turtle, which can be used in arbitrary subject or object position:

    << s p o ~ e >>

which expands in Turtle, following the best practice, as follows:

    << s p o ~ e >> p1 o1 .   ==>   e rdf:reifies <<( s p o )>> .  e p1 o1 .
    s1 p1 << s p o ~ e >> .   ==>   e rdf:reifies <<( s p o )>> .  s1 p1 e .
   