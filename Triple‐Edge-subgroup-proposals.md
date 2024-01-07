## Some inputs:

This page will become a self-contained proposal.

For now some inputs are from

Named Occurrence sketch:
https://lists.w3.org/Archives/Public/public-rdf-star-wg/2024Jan/0000.html

Previous tripe term sketch:
https://lists.w3.org/Archives/Public/public-rdf-star-wg/2023Dec/0033.html

and the email threads arising.

There is also: [semantics description for 2024Jan/0000.html](https://github.com/w3c/rdf-star-wg/wiki/Semantics:-Andy's-proposal)

## Intro

Key concepts / new RDF terms

"What's new?"

### Motivating factors / technical use case

* Unasserted triples, quotation - talking about something that is not asserted (not a triple in the graph)

> annotation (talking about something asserted) and quoting (talking about something _not_ asserted) — see near the end of https://www.w3.org/2023/11/16-rdf-star-minutes.html

* Talking about talking about something that is asserted.

Quotation implies??

## Motivating example

Based on annotation syntax?
Alternative? Assertion and "occurrence" written explicitly

"Unasserted"


## Terminology

### RDF Triple
[Triples are defined in RDF 1.1](https://www.w3.org/TR/rdf11-concepts/#section-triples). Furthermore defined here, an RDF triple *denotes* its abstract structure. This is a mathematical or "platonic" *type* (cf. [types and universals](https://plato.stanford.edu/entries/types-tokens/#TypUni)). This is why adding such to a set can only be done once, as it is *the same triple*.

### RDF Triple Occurrence
An *occurrence* of a triple is a *use* of it (presumably *through* but not *as* [tokens](https://plato.stanford.edu/entries/types-tokens/#Occ)), on the level of the abstract syntax (as in an interpretation of an RDF representation).

This is closely related to the (non-normative) definition of a [reified RDF statement](https://www.w3.org/TR/rdf11-mt/#reification):

> The subject of a reification is intended to refer to a concrete realization of an RDF triple, such as a document in a surface syntax, rather than a triple considered as an abstract object. This supports use cases where properties such as dates of composition or provenance information are applied to the reified triple, which are meaningful only when thought of as referring to a particular instance or token of a triple.

There can be only one such *asserted* occurrence per RDF graph, which is defined as a set of triples. A triple *in* that set is *asserted*.

### LPG Edge
In [Labelled Property Graphs](https://en.wikipedia.org/wiki/Graph_database#Labeled-property_graph), there can be multiple edges (specifically *arcs*, i.e. directed edges) between nodes, each *labelled* with the *same* "relationship type" (or even with multiple labels on the edge itself). The edge itself can also have other properties, but not relationships. This is different (in many ways) from triples and occurrences thereof. Also, there seems to be no concept of *asserted* in LPGs.

### RDF Named Triple
A *named triple* is a name associated with a triple. While a triple *itself* denotes an abstract structure, naming it does not denote this "type", but names a a distinct occurrence thereof. The name is an IRI or a bnode. Assigning a name to a triple occurrence does not assert it - it remains *unasserted*.

There can be multiple such occurrences *described* in a graph (i.e. as subjects or objects of triples asserted in that graph).

The name of a triple occurrence *denotes* an RDF *claim* (now further defined).

### RDF Claim

A *claim* is the conceptual *meaning* of a triple, i.e. the conceptual relationship it expresses *if* asserted in a graph, [as defined in RDF 1.1 concepts](https://www.w3.org/TR/rdf11-concepts/#resources-and-statements):

> Asserting an RDF triple says that some relationship, indicated by the predicate, holds between the resources denoted by the subject and object. This statement corresponding to an RDF triple is known as an RDF statement.

The difference between a claim and this *statement* is that the statement is defined as asserted, a claim is defined as the meaning it would denote *if* asserted. A triple may mean different things in different graphs. Unasserted, the claim is "what it would mean" (like a hypothesis).

There is a *restriction* such that a *named* occurrence of a triple cannot name ("be paired with") multiple triple occurrences in the same RDF graph. This is the same kind of restriction that [RDF named graphs](https://www.w3.org/TR/rdf11-concepts/#dfn-named-graph) have, in that:

> Graph names are unique within an RDF dataset.

The claim that is denoted by such a name however, may be *the same* as another claim, under certain entailments. Therefore, two names for two different triples, i.e. two different abstract structures, may denote the same intended meaning, i.e. one claim. They still name two different occurrences, since the triples themselves are different, just as `<clarkkent>` and `<superman>` remain distinct IRIs even if they denote the same resource.

### RDF Fact

Depending on whether you *believe in*, or *accept*, an RDF graph, i.e. a set of triples, it can be interpreted either as meaning a set of statements as *facts* (some of which can be facts about claims), or just as a set of statements as claims (some of which can make claims about claims).


## RDF Data Model

For a named occurrence approach:
https://lists.w3.org/Archives/Public/public-rdf-star-wg/2024Jan/0000.html

    graph            ::= (triple)* 
    triple           ::= subject predicate object 
    subject          ::= iri | BlankNode | tripleOccurrence 
    predicate        ::= iri 
    object           ::= term 
    term             ::= iri | BlankNode | literal | tripleOccurrence 
    tripleOccurrence ::= identifier triple
    identifier       ::= iri | BlankNode  

### RDF 1.2 Concepts changes

## Semantics

**Note:**<br/>
A _term_ is denoted by `r`, a _triple_ by `t`, and a _graph_ by `g`.<br/>
Given a _tripleOccurrence_ `r`, we denote the identifier of `r` as `r.id`, and the subject, predicate, object of `r` as `r.s`, `r.p`, `r.o`, respectively.<br/>
Given a _triple_ `t`, we denote the subject, predicate, object of `t` as `t.s`, `t.p`, `t.o`, respectively.<br/>
RDF 1.1 syntax is the above without the _tripleOccurrence_ category.

An RDF-star simple interpretation `I` is a structure <<code>IR</code>, <code>IP</code>, <code>IS</code>, <code>IL</code>, <code>IEXT</code>, <code>IT</code>, <code>IO</code>> consisting of:
1. A non-empty set <code>IR</code> of _resources_, called the domain or universe of <code>I</code>.
2. A set <code>IP</code>, called the set of _properties_ of <code>I</code>.
3. A mapping <code>IS</code> from IRIs into <code>IR ⋃ IP</code>, called the _interpretation_ of IRIs.
4. A partial mapping <code>IL</code> from _literal_ into <code>IR</code>, called the _interpretation_ of literals.</br>
5. A mapping <code>IEXT</code> from <code>IP</code> into <code>2<sup>IR x IR</sup></code>, called the _extension_ of properties. </br>
6. A binary relation <code>IO</code> over <code>IR x (IR x IP x IR)</code>, called the _occurrence of a triple term_.

<code>A</code> is a mapping from _BlankNode_ to <code>IR</code>.
<p>
Given `I` and `A`, the function <code>\[I+A\](.)</code> is defined over _terms_, _triples_, and _graphs_ as follows.

* <code>\[I+A\](r) = IL(r)</code>    if `r` is a _literal_ <br/>
* <code>\[I+A\](r) = IS(r)</code>    if `r` is a _iri_ <br/>
* <code>\[I+A\](r) = A<sub></sub>(r)</code>     if `r` is a _BlankNode_ <br/>
* <code>\[I+A\](r) = \[I+A\](r\.id)</code>    if `r` is a _tripleOccurrence_<br/>

<p>

* <code>\[I+A\](t) = TRUE</code> if and only if </br>
	<code><\[I+A\](t.s),\[I+A\](t.o)> ∈ IEXT([I+A\](t.p))</code> and
	* <code><\[I+A\](ts\.id), <\[I+A\](ts.s),\[I+A\](ts.p),\[I+A\](ts.o)>> ∈ IO</code>
    <br> if <code>t.s</code> is a _tripleOccurrence_ <code>ts</code></br>
	* <code><\[I+A\](to\.id), <\[I+A\](to.s),\[I+A\](to.p),\[I+A\](to.o)>> ∈ IO</code>
    <br> if <code>t.o</code> is a _tripleOccurrence_ <code>to</code></br>
<p>

* <code>\[I+A\](g) = TRUE</code> if and only if <code> ∀ t ∈ g . \[I+A\](t) = TRUE</code>

An interpretation `I` is called a _model_ of a graph `g` if there exists <code>A</code> such that <code>\[I+A\](g) = TRUE</code>.<br/>
The set of all models of a graph `g` is called `models(g)`.

Simple entailment: `g ⊨ g'` if and only if `models(g) ⊆ models(g')`.

## Concrete Syntax

### Turtle

A named occurrence is written in Turtle as an RDF term:

    << occurrenceName | :s :p :o >>

This names an occurrence of the triple s p o.

The triple is not asserted, keeping "assertion" and "occurrence" as 
orthogonal concepts even if they might commonly be used together.

occurrenceName is a URI or blank node, including [] (the ANON terminal 
rule 47 in Turtle - no triples inside the []).

The occurrence name can be repeated with it being the same named 
occurrence term:

It can be used with a predicateObjectList (rule [14] in RDF 1.1 Turtle)

    << _:a | :s :p :o >>
       :starts 1999 ;
       :finishes 2000 .

or using the occurrence name for one of the triples:

    << _:a | :s :p :o >> 
        :starts 1999 .
    _:a :finishes 2000 .


The name can be omitted - a blank node is generated by the parser:

    << :s :p :o >> :q 123 .

### N-Triples

In N-Triples, reflecting the RDF abstract data model, there is a new 
syntax form for a named occurrence term:

    << _:a | :s :p :o >> :q 123 .

In N-triples, the name is required. There are no shorthand forms.


## RDF Graph Merge

Graph merge happens as before - blank nodes need to be kept apart.

## Annotation Syntax

Input material from email:
> Annotation syntax is Turtle/TriG syntax that both asserts a triple, and 
> uses an occurrence of that triple.

> :liz :spouse :dick {| id:1 | :start 1964; :end 1974 |} .
> :liz :spouse :dick {| id:2 | :start 1975; :end 1976 |} .

> which would generate to 6 triples and there are 5 unique triples - the 
> RDF graph does not have a duplicate asserted triple.

>     :liz :spouse :dick .
>      << id:1 | :liz :spouse :dick >> ;
>           :start 1964;
>           :end 1974 .
>      << id:2 | :liz :spouse :dick >> ;
>           :start 1975;
>           :end 1976 .

## SPARQL

Assumption: The RDF 1.2 features map into SPARQL.

Test: SPARQL syntax "Turtle+variables"

Named occurrences

### Syntax

New type of patterns?
New functions? Accessors and creators

Consequences on property paths

### Evaluation
?? Simple entailment consequences??

## Items to discuss

Unordered

* Graphs, graph terms, named graphs, graph occurrences.
* Terminology "Edges"? "occurrences"? "usage"?
* Do occurrences "infer"?
* Name sharing (one name, two occurrences) Exactly one? Relationship to merge?
* type, instance, occurrence
