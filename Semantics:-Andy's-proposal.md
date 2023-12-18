# RDF-star semantics: Andy's proposal as understood by Enrico (DRAFT 2023.12.18)

## ABSTRACT SYNTAX:

_`graph              ::= *(triple)`_ <br/>
_`triple             ::= no-lit-term iri term`_ <br/>
_`no-lit-term        ::= iri | bnode | triple-term`_ <br/>
_`term               ::= no-lit-term | literal`_ <br/>
<span style="background-color:yellow;">_`triple-term        ::= [iri | bnode] triple`_ </span><br/>

Terms are denoted by `r`, triples by `t`, and graphs by `g`.<br/>
<span style="background-color:yellow;">Given a triple term `r`, we denote the identifier of `r` as `r.id`, and the subject, predicate, object of `r` as `r.s`, `r.p`, `r.o`, respectively.<br/>
Given a triple `t`, we denote the subject, predicate, object of `t` as `t.s`, `t.p`, `t.o`, respectively.</span><p/>
In <span style="background-color:yellow;">yellow</span> the parts added to the syntax and semantics of RDF 1.1. to obtain the syntax and semantics of RDF-star.

## SEMANTICS:

An RDF-star simple interpretation `I` is a structure <<code>IR</code>, <code>IP</code>, <code>IS</code>, <code>IL</code>, <code>IEXT</code>, <span style="background-color:yellow;"><code>IO</code></span>> consisting of:
1. A non-empty set <code>IR</code> of _resources_, called the domain or universe of <code>I</code>.
2. A set <code>IP</code>, called the set of _properties_ of <code>I</code>.
3. A mapping <code>IS</code> from IRIs into <code>IR ⋃ IP</code>, called the _interpretation_ of IRIs.
4. A partial mapping <code>IL</code> from _literals_ into <code>IR</code>, called the _interpretation_ of literals.</br>
5. A mapping <code>IEXT</code> from <code>IP</code> into <code>2<sup>IR x IR</sup></code>, called the _extension_ of properties. </br>
6. <span style="background-color:yellow;">A binary relation <code>IO</code> over <code>(IR x IP x IR) x IR</code>, called the _occurrence_ of triple terms.</span>

<code>A</code> is a mapping from _blank nodes_ to <code>IR</code>.

<p>

Given `I` and `A`, the function <code>\[I+A\](.)</code> is defined over _terms_, _triples_, and _graphs_ as follows.

* <code>\[I+A\](r) = IL(r)</code>    if `r` is a _literal_ <br/>
* <code>\[I+A\](r) = IS(r)</code>    if `r` is a _IRI_ <br/>
* <code>\[I+A\](r) = A<sub></sub>(r)</code>     if `r` is a _blank node_ <br/>
* <span style="background-color:yellow;"><code>\[I+A\](r) = \[I+A\](r\.id)</code>    if `r` is a _triple term_</span>

<p>

* <code>\[I+A\](t) = TRUE</code> if and only if </br>
	<code><\[I+A\](t.s),\[I+A\](t.o)> ∈ IEXT([I+A\](t.p))</code> and
	* <span style="background-color:yellow;"><code><<\[I+A\](ts.s),\[I+A\](ts.p),\[I+A\](ts.o)>, \[I+A\](ts\.id)> ∈ IO</code>
    <br> if <code>t.s</code> is a _triple term_ <code>ts</code></span></br>
	* <span style="background-color:yellow;"><code><<\[I+A\](to.s),\[I+A\](to.p),\[I+A\](to.o)>, \[I+A\](to\.id)> ∈ IO</code>
    <br> if <code>t.o</code> is a _triple term_ <code>to</code></span></br>

<p>

* <code>\[I+A\](g) = TRUE</code> if and only if <code> ∀ t ∈ g . \[I+A\](t) = TRUE</code>

An interpretation `I` is called a _model_ for `g` if there exists <code>A</code> such that <code>\[I+A\](g) = TRUE</code>.

Simple entailment: `g ⊨ g'` if and only if `models(g) ⊆ models(g')`.

( A review of the standard semantics of RDF 1.0: [semantics of RDF.pdf](https://github.com/w3c/rdf-star-wg/files/11849881/semantics.of.RDF.pdf) ).

## EXAMPLE CASES IN CONCRETE SYNTAX:

    << :wed-1 | :liz :spouse :richard >>
     :start 1964 ;
     :end 1974 .
    << :wed-2 | :liz :spouse :richard >>
     :start 1975 ;
     :end 1976 .

### Examples of shortcuts in concrete syntax:
* Triple term shortcut: <code><< :s :p :o >></code>  ➡️ <br/>
  <code><< [] | :s :p :o >></code>
* Annotation shortcut: 
<code>:s :p :o {| :id | :p1 o1; :p2 o2 |} .</code>  ➡️ <br/>
<code><< :id | :s :p :o >> :p1 o1; :p2 o2 .</code><br/>
<code>:s :p :o .</code>
