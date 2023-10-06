# RDF-star semantics: basic framework

## ABSTRACT SYNTAX:

_`graph              ::= *(triple)`_ <br/>
_`triple             ::= no-literal-term iri term`_ <br/>
_`no-literal-term    ::= iri | bnode | quoted-triple-term`_ <br/>
_`term               ::= no-literal-term | literal`_ <br/>
_`quoted-triple-term ::= CG-qtt | CG-TEP-qtt | ASS-qtt | ...`_ <br/>
_`xxx-qtt            ::= no-literal-term iri term`_

Terms are denoted by `r`, triples by `t`, and graphs by `g`.<br/>
Given a triple or quoted triple term `a`, we denote the subject, predicate, and object of `a` as `a.s`, `a.p`, and `a.o`, respectively.

## SEMANTICS:

An RDF-star interpretation `I` is a structure:

* <code>< \< IR, IP, IS<sub>0</sub>, IL<sub>0</sub>, IEXT<sub>0</sub> \>, IT<sub>0</sub>, <br/>
  &nbsp;&nbsp;&nbsp;\< IR, IP, IS<sub>1</sub>, IL<sub>1</sub>, IEXT<sub>1</sub> \>, IT<sub>1</sub>, ... > </code><br/>

such that:

* <code>\< IR, IP, IS<sub>i</sub>, IL<sub>i</sub>, IEXT<sub>i</sub> \></code> is a RDF 1.1 simple interpretation.
* <code>IT<sub>i</sub></code> is a mapping from `IRxIPxIR` to `IR`, <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;such that: <code>∀ <x,y,z> ∈ dom(IT<sub>i</sub>). <x,z> ∈ IEXT<sub>i</sub>(y).</code> <br/>

<p>

* <code>A<sub>i</sub></code> are mappings from _blank nodes_ to `IR`. <br/>

<p>

Given `I`, <code>\[I<sub>i</sub>+A<sub>j</sub>\]</code> is a function defined over _RDF-star terms_ and _RDF-star triples_ as follows.

* <code>\[I<sub>i</sub>+A<sub>j</sub>\](r) = IL<sub>i</sub>(r)</code>    if `r` is a _literal_ <br/>
* <code>\[I<sub>i</sub>+A<sub>i</sub>\](r) = IS<sub>i</sub>(r)</code>    if `r` is a _IRI_ <br/>
* <code>\[I<sub>i</sub>+A<sub>j</sub>\](r) = A<sub>j</sub>(r)</code>     if `r` is a _blank node_ <br/>
* <code>\[I<sub>i</sub>+A<sub>0</sub>\](r) = IT<sub>1</sub>(<\[I<sub>0</sub>+A<sub>0</sub>\](r.s),\[I<sub>0</sub>+A<sub>0</sub>\](r.p),\[I<sub>0</sub>+A<sub>0</sub>\](r.o)>)</code>    if `r` is a _CG (Community Group) quoted triple term_ <br/>
* <code>\[I<sub>i</sub>+A<sub>0</sub>\](r) = IT<sub>2</sub>(<\[I<sub>2</sub>+A<sub>0</sub>\](r.s),\[I<sub>2</sub>+A<sub>0</sub>\](r.p),\[I<sub>2</sub>+A<sub>0</sub>\](r.o)>)</code>    if `r` is a _CG-TEP (Community Group with TEP) quoted triple term_ <br/>
* <code>\[I<sub>0</sub>+A<sub>0</sub>\](r) = IT<sub>0</sub>(<\[I<sub>0</sub>+A<sub>0</sub>\](r.s),\[I<sub>0</sub>+A<sub>0</sub>\](r.p),\[I<sub>0</sub>+A<sub>0</sub>\](r.o)>)</code>    if `r` is an _ASS (Asserted) quoted triple term_ <br/>
* <code>\[I<sub>i</sub>+A<sub>j</sub>\](r) = ...</code>     if `r` is a _xxx quoted triple term_<br/>

<p>

* <code>\[I<sub>0</sub>+A<sub>0</sub>\](t) = TRUE</code> if and only if <code><\[I<sub>0</sub>+A<sub>0</sub>\](t.s),\[I<sub>0</sub>+A<sub>0</sub>\](t.o)> ∈ IEXT<sub>0</sub>(IS<sub>0</sub>(t.p))</code><br/>

<p>

* <code>\[I<sub>0</sub>+A<sub>0</sub>\](g) = TRUE</code> if and only if <code> ∀ t ∈ g . \[I<sub>0</sub>+A<sub>0</sub>\](t) = TRUE</code> <br/>

An interpretation `I` is called a _model_ for `g` if there exists <code>A<sub>0</sub></code> such that <code>\[I<sub>0</sub>+A<sub>0</sub>\](g) = TRUE</code>.

Simple entailment: `g ⊨ g'` if and only if `models(g) ⊆ models(g')`.

( A review of the standard semantics of RDF 1.0: [semantics of RDF.pdf](https://github.com/w3c/rdf-star-wg/files/11849881/semantics.of.RDF.pdf) ).


## DIFFERENT INTERPRETATIONS OF QUOTED TRIPLE TERM TYPES:

### Properties:

  - transparent: same `IEXT`
  - locally opaque: one <code>IEXT<sub>i</sub></code> for each set `i` of quoted triples
  - opaque — one <code>IEXT<sub>i</sub></code> for all quoted triples

### IRIs:

  - transparent: same `IS`
  - locally opaque: one <code>IS<sub>i</sub></code> for each set `i` of quoted triples
  - opaque — one <code>IS<sub>i</sub></code> for all quoted triples

### Bnodes:

  - transparent: same `A`
  - locally opaque: one <code>A<sub>i</sub></code> for each set `i` of quoted triples
  - opaque — one <code>A<sub>i</sub></code> for all quoted triples

### Literals:

  - transparent: same `IL`
  - locally opaque: one <code>IL<sub>i</sub></code> for each set `i` of quoted triples
  - opaque — one <code>IL<sub>i</sub></code> for all quoted triples

## EXAMPLE CASES IN CONCRETE SYNTAX:

  - CG (Community Group) quoted triple terms have opaque IRIs and Literals, transparent BNodes, and opaque properties::

    ```
    << dbr:Linköping dbo:populationTotal "104232"^^xsd::nonNegativeInteger >>
        :type rdf-star:triple ;
        :source <https://dbpedia.org/data/Linköping.ttl> .
    ```

  - CG-TEP (Community Group with TEP) quoted triple terms have transparent IRIs, Literals, and BNodes, and opaque properties:

    ```
    rdf:type rdf:type rdf-star:TransparencyEnablingProperty .
    :measuredOn rdf:type rdf-star:TransparencyEnablingProperty .
    << dbr:Linköping dbo:populationTotal "104232"^^xsd::nonNegativeInteger >>
        :type rdf-star:statement ;
        :measuredOn "2010-12-31"^^xsd:date .
    ```

  - ASS (Asserted) quoted triple terms have transparent IRIs, BNodes, and Literals, and transparent properties - this captures the representation of events and of n-ary relations:

    ```
    <<< :john :teaches :cs101 >>> 
         rdf:type rdf-star:event ; 
         rdf:type :teaching ; 
         dct:Location dbr:Stanford_University .
    ```
