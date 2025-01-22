# RDF-star liberal baseline (2025-01-22)

## ABSTRACT GRAMMAR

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

---

Suggestion for simplification of the grammar (same language):

```
graph                 ::= triple*
triple                ::= tripleStructure
tripleStructure       ::= subject predicate object
subject               ::= iri | blankNode | tripleTerm
predicate             ::= iri 
object                ::= term
tripleTerm            ::= tripleStructure
term                  ::= iri | blankNode | literal | tripleTerm
```

---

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
6. ⏩ <span style="color:blue;">An injective mapping `RE` from `IR x IP x IR` into `IR`, called the _interpretation_ of triple terms.</span> ⏪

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


## RDF SEMANTICS

⏩<span style="color:blue;"> RDF interpretations add the following new IRI with the namespace prefix rdf: `rdf:reifies`. </span>⏪️


⏩ <span style="color:blue;">The rdfD2 RDF entailment pattern is replaced by the following entailment pattern, so to have a sound and complete set of metamodelling RDF entailment patterns:</span> ⏪

| | if the triple structure appears in S | then S RDF entails |
| --- | --- | --- |
| ***rdfD2-ts*** | sss aaa ooo</span> | aaa <span style="color:red;">rdf:type rdf:Property</span> . |

#### Notes:
* RDF 1.1 RDF semantics is the above without the parts within ⏩<span style="color:blue;">...</span>⏪ marks.

## RDFS SEMANTICS

⏩<span style="color:blue;"> RDFS Interpretations add the following new IRI with the namespace prefix rdfs: `rdfs:Proposition`. </span>⏪️

RDFS semantics restricts the function `[I+A](.)` with the following additional _metamodelling_ condition:

⏩ <span style="color:blue;">
`<r, [I+A](rdfs:Proposition)> ∈ IEXT([I+A](rdf:type))` <br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if `∃ x,y,z . RE(x,z,y)=r` or <br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if `∃ x . <x,r> ∈ IEXT([I+A](rdf:reifies)) `
</span> ⏪️

⏩ <span style="color:blue;">The rdfs4a and rdfs4b RDFS entailment patterns are replaced by the following entailment patterns:</span> ⏪

| | if the triple structure appears in S | then S RDFS entails |
| --- | --- | --- |
| ***rdfs4a-ts*** | sss aaa ooo</span> | sss <span style="color:red;">rdf:type rdfs:Resource</span> . |
| ***rdfs4b-ts*** | sss aaa ooo</span> | ooo <span style="color:red;">rdf:type rdfs:Resource</span> . |

⏩ <span style="color:blue;">Additional metamodelling RDFS entailment patterns:</span> ⏪

| | if S contains | then S RDFS entails |
| --- | --- | --- |
| ***rdfs14*** | xxx <span style="color:red;">rdf:type rdfs:Resource</span><br/>yyy <span style="color:red;">rdf:type rdf:Property</span><br/>zzz <span style="color:red;">rdf:type rdfs:Resource</span><br/> | <span style="color:red;"><<(xxx yyy zzz)>> rdf:type rdfs:Proposition</span> . |

⏩ <span style="color:blue;">Alternative incomplete simpler metamodelling RDFS entailment patterns:</span> ⏪

| | if the triple structure appears in S | then S RDFS entails |
| --- | --- | --- |
| ***rdfs15*** | sss aaa <span style="color:red;"><<(xxx yyy zzz)>></span> | <span style="color:red;"><<(xxx yyy zzz)>> rdf:type rdfs:Proposition</span> . |
| ***rdfs16*** | <span style="color:red;"><<(xxx yyy zzz)>></span> aaa ooo | <span style="color:red;"><<(xxx yyy zzz)>> rdf:type rdfs:Proposition</span> . |

⏩ <span style="color:blue;">Alternative incomplete even simpler metamodelling RDFS entailment patterns:</span> ⏪

| | if S contains | then S RDFS entails |
| --- | --- | --- |
| ***rdfs17*** | sss aaa <span style="color:red;"><<(xxx yyy zzz)>></span> | <span style="color:red;"><<(xxx yyy zzz)>> rdf:type rdfs:Proposition</span> . |
| ***rdfs18*** | <span style="color:red;"><<(xxx yyy zzz)>></span> aaa ooo | <span style="color:red;"><<(xxx yyy zzz)>> rdf:type rdfs:Proposition</span> . |

⏩ <span style="color:blue;">Additional RDFS axiomatic triple:</span> ⏪<br/>
<span style="color:blue;">`rdf:reifies rdf:range rdfs:Proposition .`</span>

#### Notes:
* RDF 1.1 RDFS semantics is the above without the parts within ⏩<span style="color:blue;">...</span>⏪ marks.
* The above entailment pattern are valid only for generalised RDFS; for RDFS, we have to use a restricted set of sound and incomplete entailment patterns.


## BEST PRACTICE (informative)

The RDF-concepts and RDF-primer documents should be conveying the right message 😊, namely reification is sanctioned only if it makes use of the property `rdf:reifies` or any of its subproperties; the subject of `rdf:reifies` is called a reifier and the object is called a proposition.


## TURTLE SYNTAX (informative)

A triple term is represented in Turtle as follows:

    <<( s p o )>>

The following *temporary* shortcut for a term (a _triple term reifier_) is added to Turtle, which can be used in arbitrary subject or object position:

    << s p o ~ e >>

which expands in Turtle, following the best practice, as follows:

    << s p o ~ e >> p1 o1 .   ==>   e rdf:reifies <<( s p o )>> .  e p1 o1 .
    s1 p1 << s p o ~ e >> .   ==>   e rdf:reifies <<( s p o )>> .  s1 p1 e .
   