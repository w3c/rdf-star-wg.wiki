# RDF-star alternative baseline<br>(WORKING DRAFT 2024.11.07)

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
6. ⏩ <span style="color:blue;">An injective function `RE` from `IR x IP x IR` into `IR`, called the _denotation_ of triple terms.</span> ⏪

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

RDF semantics restricts the function `[I+A](.)` with the following additional conditions:

⏩ <span style="color:blue;">
`[I+A](t) = TRUE` &nbsp; implies 
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `<[I+A](t.s), [I+A](rdf:tripleTerm)> ∈ IEXT([I+A](rdf:type))`
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if `t.s` is a _triple term_
</span> ⏪️

⏩ <span style="color:blue;">
`[I+A](t) = TRUE` &nbsp; implies 
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `<[I+A](t.o), [I+A](rdf:tripleTerm)> ∈ IEXT([I+A](rdf:type))`
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if `t.o` is a _triple term_
</span> ⏪️

⏩ <span style="color:blue;">
`[I+A](t) = TRUE` &nbsp; implies 
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `<[I+A](t.p), [I+A](rdf:ReificationProperty)> ∈ IEXT([I+A](rdf:type))`
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if `<[I+A](t.o), [I+A](rdf:tripleTerm)> ∈ IEXT([I+A](rdf:type))`
</span> ⏪️

⏩ <span style="color:blue;">
`[I+A](t) = TRUE` &nbsp; implies 
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `<[I+A](t.p), [I+A](rdf:InverseReificationProperty)> ∈ IEXT([I+A](rdf:type))`
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if `<[I+A](t.s), [I+A](rdf:tripleTerm)> ∈ IEXT([I+A](rdf:type))`
</span> ⏪️

A _RDF interpretation_ `I` is a _RDF model_ of a graph `g` &nbsp; if and only if &nbsp; `∃ A . [I+A](g) = TRUE`.

The set of all RDF models of a graph `g` is called `rdf-models(g)`.

RDF entailment: `g ⊨ g'` &nbsp; if and only if &nbsp; `rdf-models(g) ⊆ rdf-models(g')`.

#### Notes:
* RDF 1.1 RDF semantics is the above without the parts within ⏩<span style="color:blue;">...</span>⏪ marks.

### Metamodelling: entailment patterns and axiomatic triples

| | if S contains | then S RDF entails |
| --- | --- | --- |
| ***reif1*** | sss aaa <span style="color:red;"><<(xxx yyy zzz)>></span> . | aaa <span style="color:red;">rdf:type rdf:ReificationProperty</span> . |
| ***reif2*** | <span style="color:red;"><<(xxx yyy zzz)>></span> aaa ooo . | aaa <span style="color:red;">rdf:type rdf:InverseReificationProperty</span> . |
| ***triple1*** | sss aaa <span style="color:red;"><<(xxx yyy zzz)>></span> . | <span style="color:red;"><<(xxx yyy zzz)>> rdf:type rdf:tripleTerm</span> . |
| ***triple2*** | <span style="color:red;"><<(xxx yyy zzz)>></span> aaa ooo . | <span style="color:red;"><<(xxx yyy zzz)>> rdf:type rdf:tripleTerm</span> . |


|  RDF axiomatic triples |
| --- |
| <span style="color:red;"> rdf:reifies rdf:type rdf:ReificationProperty .</span> |

## BEST PRACTICE (informative)  -- *to be expanded...*

Strengthen the [RDF 1.2 Concepts and Abstract Syntax](https://w3c.github.io/rdf-concepts/spec/) document in the following part, to reflect that triple terms SHOULD appear only in object position: 

A [triple term](https://w3c.github.io/rdf-concepts/spec/#dfn-triple-term) is an [RDF term](https://w3c.github.io/rdf-concepts/spec/#dfn-rdf-term) with the components of an [RDF triple](https://w3c.github.io/rdf-concepts/spec/#dfn-rdf-triple), which can be used as the [object](https://w3c.github.io/rdf-concepts/spec/#dfn-object) of another triple.

and weaken or expand the following, to reflect that we can use alternative reification properties:

Every [triple](https://w3c.github.io/rdf-concepts/spec/#dfn-rdf-triple) with a [triple term](https://w3c.github.io/rdf-concepts/spec/#dfn-triple-term) as its object SHOULD use http://www.w3.org/1999/02/22-rdf-syntax-ns#reifies (rdf:reifies) as its [predicate](https://w3c.github.io/rdf-concepts/spec/#dfn-predicate). Every [triple](https://w3c.github.io/rdf-concepts/spec/#dfn-rdf-triple) whose [object](https://w3c.github.io/rdf-concepts/spec/#dfn-object) is not a [triple term](https://w3c.github.io/rdf-concepts/spec/#dfn-triple-term) SHOULD NOT use http://www.w3.org/1999/02/22-rdf-syntax-ns#reifies (rdf:reifies) as its [predicate](https://w3c.github.io/rdf-concepts/spec/#dfn-predicate).

## TURTLE SYNTAX

A triple term is represented in Turtle as follows:

    <<( s p o )>>

The following *temporary* shortcut for a term (a _triple term reifier_) is added to Turtle, which can be used in arbitrary subject or object position:

    << s p o ~ e >>

which expands in Turtle, following the best practice, as follows:

    << s p o ~ e >> p1 o1 .   ==>   e rdf:reifies <<( s p o )>> .  e p1 o1 .
    s1 p1 << s p o ~ e >> .   ==>   e rdf:reifies <<( s p o )>> .  s1 p1 e .
   