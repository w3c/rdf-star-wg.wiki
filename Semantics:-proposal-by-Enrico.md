# RDF-star semantics: #
# basic framework (instantiated for CG) by Enrico #

## ABSTRACT SYNTAX:

_`graph              ::= *(triple)`_ <br/>
_`triple             ::= no-lit-term iri term`_ <br/>
_`no-lit-term        ::= iri | bnode | quoted-triple-term`_ <br/>
_`term               ::= no-lit-term | literal`_ <br/>
_`quoted-triple-term ::= CG-qtt | CG-TEP-qtt | ASS-qtt`_ <br/>
_`CG-qtt             ::= no-lit-term iri term`_ <br/>
_`CG-TEP-qtt         ::= no-lit-term iri term`_ <br/>
_`ASS-qtt            ::= no-lit-term iri term`_

Terms are denoted by `r`, triples by `t`, and graphs by `g`.<br/>
Given a triple or quoted triple term `a`, we denote the subject, predicate, and object of `a` as `a.s`, `a.p`, and `a.o`, respectively.

## CASES IN CONCRETE SYNTAX:

  - _CG quoted triple terms_ have opaque IRIs and Literals, transparent BNodes, and opaque properties: 

    ```
    << dbr:Linköping dbo:populationTotal "104232"^^xsd::nonNegativeInteger >>
        :type rdf-star:triple ;
        :source <https://dbpedia.org/data/Linköping.ttl> .
    ```

  - _CG-TEP quoted triple terms_ have transparent IRIs, Literals, and BNodes, and opaque properties:

    ```
    rdf:type rdf:type rdf-star:TransparencyEnablingProperty .
    :measuredOn rdf:type rdf-star:TransparencyEnablingProperty .
    << dbr:Linköping dbo:populationTotal "104232"^^xsd::nonNegativeInteger >>
        :type rdf-star:statement ;
        :measuredOn "2010-12-31"^^xsd:date .
    ```

  - _ASS quoted triple terms_ have transparent IRIs, BNodes, and Literals, and transparent properties - this captures the representation of events and of n-ary relations:

    ```
    <<< :john :teaches :cs101 >>> 
        rdf:type rdf-star:event ; 
        rdf:type :teaching ; 
        dct:Location dbr:Stanford_University .
    ```

## SEMANTICS:

An RDF-star interpretation `I` is a structure:

< <code>\< IR, IP, IS<sub>ASS</sub>, IL<sub>ASS</sub>, IEXT<sub>ASS</sub> \>, IT<sub>ASS</sub></code> ,<br/>
  &nbsp;&nbsp;&nbsp; <code>\< IR, IP, IS<sub>CG</sub>, IL<sub>CG</sub>, IEXT<sub>CG</sub> \>, IT<sub>CG</sub></code> ,<br/>
 &nbsp;&nbsp;&nbsp; <code>\< IR, IP, IS<sub>CG-TEP</sub>, IL<sub>CG-TEP</sub>, IEXT<sub>CG-TEP</sub> \>, IT<sub>CG-TEP</sub></code> ><br/>

such that (with i ∈ {<code>ASS</code>,<code>CG</code>,<code>CG-TEP</code>}):

* Each <code>\< IR, IP, IS<sub>i</sub>, IL<sub>i</sub>, IEXT<sub>i</sub> \></code> is a RDF 1.1 simple interpretation.<br/>
* The interpretation of a graph without quoted triple terms is reduced to the RDF 1.1 simple interpretation:<br/>
  &nbsp;&nbsp;&nbsp;&nbsp; <code>\< IR, IP, IS<sub>ASS</sub>, IL<sub>ASS</sub>, IEXT<sub>ASS</sub> \></code>.<br/>
* Each <code>IT<sub>i</sub></code> interprets quoted triple terms as resources, <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;namely it is a mapping from `IRxIPxIR` to `IR`, satisfying in addition: <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;<code>∀ <x,y,z> ∈ dom(IT<sub>i</sub>). <x,z> ∈ IEXT<sub>i</sub>(y).</code> <br/>
* _IRIs_ and _literals_ are transparent in CG-TEP quoted triple terms_, namely:<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;<code>IS<sub>CG-TEP</sub> = IS<sub>ASS</sub></code> and <code>IL<sub>CG-TEP</sub> = IL<sub>ASS</sub></code>.

<p>

* <code>A<sub></sub></code> is (the only) mapping from _blank nodes_ to `IR`; <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;therefore _blank nodes_ are transparent in _quoted triple terms_. <br/>

<p>

Given `I` and `A`, the function <code>\[I<sub>i</sub>+A<sub></sub>\](.)</code> is defined over _terms_, _triples_, and _graphs_ as follows.

* <code>\[I<sub>i</sub>+A<sub></sub>\](r) = IL<sub>i</sub>(r)</code>    if `r` is a _literal_ <br/>
* <code>\[I<sub>i</sub>+A<sub></sub>\](r) = IS<sub>i</sub>(r)</code>    if `r` is a _IRI_ <br/>
* <code>\[I<sub>i</sub>+A<sub></sub>\](r) = A<sub></sub>(r)</code>     if `r` is a _blank node_ <br/>
* <code>\[I<sub>i</sub>+A<sub></sub>\](r) = IT<sub>CG</sub>(<\[I<sub>CG</sub>+A<sub></sub>\](r.s),\[I<sub>CG</sub>+A<sub></sub>\](r.p),\[I<sub>CG</sub>+A<sub></sub>\](r.o)>)</code>    <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;if `r` is a _CG quoted triple term_ <br/>
* <code>\[I<sub>i</sub>+A<sub></sub>\](r) = IT<sub>CG-TEP</sub>(<\[I<sub>CG-TEP</sub>+A<sub></sub>\](r.s),\[I<sub>CG-TEP</sub>+A<sub></sub>\](r.p),\[I<sub>CG-TEP</sub>+A<sub></sub>\](r.o)>)</code>    <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;if `r` is a CG-TEP quoted triple term_ <br/>
* <code>\[I<sub>i</sub>+A<sub></sub>\](r) = IT<sub>ASS</sub>(<\[I<sub>ASS</sub>+A<sub></sub>\](r.s),\[I<sub>ASS</sub>+A<sub></sub>\](r.p),\[I<sub>ASS</sub>+A<sub></sub>\](r.o)>)</code>    <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;if `r` is an _ASS quoted triple term_ <br/>

<p>

* <code>\[I<sub>ASS</sub>+A<sub></sub>\](t) = TRUE</code> if and only if <code><\[I<sub>ASS</sub>+A<sub></sub>\](t.s),\[I<sub>ASS</sub>+A<sub></sub>\](t.o)> ∈ IEXT<sub>ASS</sub>(IS<sub>ASS</sub>(t.p))</code><br/>

<p>

* <code>\[I<sub>ASS</sub>+A<sub></sub>\](g) = TRUE</code> if and only if <code> ∀ t ∈ g . \[I<sub>ASS</sub>+A<sub></sub>\](t) = TRUE</code> <br/>

An interpretation `I` is called a _model_ for `g` if there exists <code>A<sub></sub></code> such that <code>\[I<sub>ASS</sub>+A<sub></sub>\](g) = TRUE</code>.

Simple entailment: `g ⊨ g'` if and only if `models(g) ⊆ models(g')`.

( A review of the standard semantics of RDF 1.0: [semantics of RDF.pdf](https://github.com/w3c/rdf-star-wg/files/11849881/semantics.of.RDF.pdf) ).
