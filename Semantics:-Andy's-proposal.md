# RDF-star semantics: Andy's proposal
# (DRAFT 2024.01.05) 
<p>

## ABSTRACT SYNTAX:

    graph            ::= (triple)* 
    triple           ::= subject predicate object 
    subject          ::= iri | BlankNode | tripleOccurrence 
    predicate        ::= iri 
    object           ::= term 
    term             ::= iri | BlankNode | literal | tripleOccurrence 
    tripleOccurrence ::= identifier triple
    identifier       ::= iri | BlankNode  

**Note:**<br/>
A _term_ is denoted by `r`, a _triple_ by `t`, and a _graph_ by `g`.<br/>
Given a _tripleOccurrence_ `r`, we denote the identifier of `r` as `r.id`, and the subject, predicate, object of `r` as `r.s`, `r.p`, `r.o`, respectively.<br/>
Given a _triple_ `t`, we denote the subject, predicate, object of `t` as `t.s`, `t.p`, `t.o`, respectively.<br/>
RDF 1.1 syntax is the above without the _tripleOccurrence_ category.

## SEMANTICS:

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

**Note:**<br/>
RDF 1.1 semantics is the above without the <code>IO</code> binary relation in the interpretation.<br/>
A review of the standard semantics of RDF 1.0: [semantics of RDF.pdf](https://github.com/w3c/rdf-star-wg/files/11849881/semantics.of.RDF.pdf).

## EXAMPLE CASES IN CONCRETE SYNTAX:

    << :wed-1 | :liz :spouse :richard >>
     :starts 1964 ;
     :ends 1974 .
    << :wed-1 | :richard :spouse :liz >> 
     :location :montreal .
    << :wed-2 | :liz :spouse :richard >>
     :starts 1975 ;
     :ends 1976 .
    << :wed-2 | :liz a :wife >> 
     :location :botswana .

The above entails:

    :wed-1 :starts 1964 .
    << [] | _:x a :wife >>
     :starts 1975 .

More examples:

    PREFIX: <https://schema.org/>
    << <#bp23> | <book> :datePublished 2023 >> .
    << <#bp23> | <book> :publisher <X> >> .
    <#bp23> a :PublicationEvent ;
     :location <London> .
&nbsp;

    :john :believes 
     << :s1 | << [] | :liz :spouse :richard >> 
               :starts 1964 >> .
    :s1 :certified-by :us-census .
    :paul :believes 
     << :s2 | << [] | :liz :spouse :richard >> 
               :starts 1965 >> .

### Shortcuts in concrete syntax:
* Triple term shortcut: <code><< :s :p :o >></code>  ➡️ <br/>
  <code><< [] | :s :p :o >></code>
* Annotation shortcut: 
<code>:s :p :o {| :id | :p1 o1; :p2 o2 |} .</code>  ➡️ <br/>
<code><< :id | :s :p :o >> :p1 o1; :p2 o2 .</code><br/>
<code>:s :p :o .</code>
