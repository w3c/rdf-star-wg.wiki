## SYNTAX:

_`graph              ::= *(triple)`_ <br/>
_`triple             ::= no-literal-term iri term`_ <br/>
_`no-literal-term    ::= iri | bnode | quoted-triple-term`_ <br/>
_`term               ::= no-literal-term | literal`_ <br/>
_`quoted-triple-term ::= transparent-qtt | CG-qtt | asserted-qtt | ...`_ <br/>
_`*-qtt              ::= no-literal-term iri term`_

Terms are denoted by `r`, triples by `t`, and graphs by `g`.<br/>
Given a triple or quoted triple term `a`, we denote the subject, predicate, object of `a` as `a.s`, `a.p`, `a.o` respectively.

## SEMANTICS:

An RDF-star interpretation `I` is a structure:

* < <code>\< IR, IP, IS<sub>0</sub>, IL<sub>0</sub>, IEXT<sub>0</sub> \></code>, <code>IT<sub>0</sub></code>, <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>\< IR, IP, IS<sub>1</sub>, IL<sub>1</sub>, IEXT<sub>1</sub> \></code>, <code>IT<sub>1</sub></code>, ... > <br/>

such that:

* <code>\< IR, IP, IS<sub>i</sub>, IL<sub>i</sub>, IEXT<sub>i</sub> \></code> is a RDF 1.1 simple interpretation.
* <code>IT<sub>i</sub></code> is a mapping from `IRxIPxIR` to `IR`, <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;such that: ∀ <x,y,z> ∈ dom(<code>IT<sub>i</sub></code>). <x,z> ∈ <code>IEXT<sub>i</sub></code>(y). <br/>

<p>

* <code>A<sub>i</sub></code> are mappings from _blank nodes_ to `IR`. <br/>

<p>

Given `I`, <code>\[I<sub>i</sub>+A<sub>j</sub>\]</code> is a function defined over _RDF-star terms_ and _RDF-star triples_ as follows.

* <code>\[I<sub>i</sub>+A<sub>j</sub>\](r) = IL<sub>i</sub>(r)</code>    if `r` is a _literal_ <br/>
* <code>\[I<sub>i</sub>+A<sub>i</sub>\](r) = IS<sub>i</sub>(r)</code>    if `r` is a _IRI_ <br/>
* <code>\[I<sub>i</sub>+A<sub>j</sub>\](r) = A<sub>j</sub>(r)</code>     if `r` is a _blank node_ <br/>
* <code>\[I<sub>i</sub>+A<sub>0</sub>\](r) = IT<sub>1</sub>(<\[I<sub>0</sub>+A<sub>0</sub>\](r.s),\[I<sub>0</sub>+A<sub>0</sub>\](r.p),\[I<sub>0</sub>+A<sub>0</sub>\](r.o)>)</code>    if `r` is a _transparent quoted triple term_ <br/>
* <code>\[I<sub>i</sub>+A<sub>0</sub>\](r) = IT<sub>2</sub>(<\[I<sub>2</sub>+A<sub>0</sub>\](r.s),\[I<sub>2</sub>+A<sub>0</sub>\](r.p),\[I<sub>2</sub>+A<sub>0</sub>\](r.o)>)</code>    if `r` is a _CG quoted triple term_ <br/>
* <code>\[I<sub>0</sub>+A<sub>0</sub>\](r) = IT<sub>0</sub>(<\[I<sub>0</sub>+A<sub>0</sub>\](r.s),\[I<sub>0</sub>+A<sub>0</sub>\](r.p),\[I<sub>0</sub>+A<sub>0</sub>\](r.o)>)</code>    if `r` is an _asserted quoted triple term_ <br/>
* <code>\[I<sub>0</sub>+A<sub>0</sub>\](r) = ...</code>     if `r` is a _xxx quoted triple term_<br/>

<p>

* <code>\[I<sub>0</sub>+A<sub>0</sub>\](t) = TRUE</code> if and only if<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;<code><\[I<sub>0</sub>+A<sub>0</sub>\](t.s),\[I<sub>0</sub>+A<sub>0</sub>\](t.o)> ∈ IEXT(IS(t.p))</code><br/>

<p>

* <code>\[I<sub>0</sub>+A<sub>0</sub>\](g) = TRUE</code>     iff  <code> ∀ t ∈ g . \[I<sub>0</sub>+A<sub>0</sub>\](t) = TRUE</code> <br/>

An interpretation `I` is called a _model_ for `g` if there exists <code>A<sub>0</sub></code> such that <code>\[I<sub>0</sub>+A<sub>0</sub>\](g) = TRUE</code>.

Simple entailment: `g ⊨ g'` iff `models(g) ⊆ models(g')`.

( A review of the standard semantics of RDF 1.0: [[semantics of RDF.pdf](https://github.com/w3c/rdf-star-wg/files/11849881/semantics.of.RDF.pdf)](https://github.com/w3c/rdf-star-wg/files/11849881/semantics.of.RDF.pdf) ).


## DIFFERENT INTERPRETATION OF QUOTED TRIPLE TERMS:

### Triple:

  - true in the asserted world: same `IEXT`
  - true in a different world <code>IEXT<sub>i</sub></code>
    - distinct world for each occurrence
      - distinct worlds for the same quoted triple terms appearing in distinct triples
      - same world for the same quoted triple terms appearing in distinct triples
    - special worlds — e.g., syntactic (<code>IEXT<sub>syntax</sub></code>), or same modality

### IRI:

  - transparent: same `IS`
  - opaque: distinct <code>IS<sub>i</sub></code> for each world
  - hard opaque: pairwise disjoint <code>IS<sub>i</sub></code> for each world

### Bnodes:

  - transparent: same `A`
  - opaque: distinct <code>A<sub>j</sub></code> for each world
  - hard opaque: pairwise disjoint <code>A<sub>j</sub></code> for each world

### Literals:

  - transparent: same `IL`
  - opaque: distinct <code>IL<sub>i</sub></code> for each world
  - hard opaque: pairwise disjoint <code>IL<sub>i</sub></code> for each world

## CASES:

  - "Transparent" quoted triple terms (the TEP case of the CG spec) have transparent IRIs, Literals, BNodes, and are true in an alternative world (<code>IEXT<sub>1</sub></code>):

    ```
    :measuredOn rdf:type rdf-star:TransparencyEnablingProperty .
    << dbr:Linköping dbo:populationTotal "104232"^^xsd::nonNegativeInteger >>
        :type rdf-star:statement ;
        :measuredOn "2010-12-31"^^xsd:date .
    ```

  - "CG" quoted triple terms (the basic case of the Community Group spec) have opaque IRIs and Literals, transparent BNodes, and are true in one an alternative world (<code>IEXT<sub>2</sub></code>):

    ```
    << dbr:Linköping dbo:populationTotal "104232"^^xsd::nonNegativeInteger >>
        :type rdf-star:triple ;
        :source <https://dbpedia.org/data/Linköping.ttl> .
    ```

  - "Asserted" quoted triple terms have transparent IRIs, BNodes, Literals and are true in the asserted world (<code>IEXT<sub>0</sub></code>) - this captures the representation of n-ary relations:

    ```
    << :john :teaches :cs101 >> 
        rdf:type :teaching ; 
        dct:Location  dbr:Stanford_University .
    ```