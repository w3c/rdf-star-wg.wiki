## SYNTAX:

_`graph              ::= *(triple)`_ <br>
_`triple             ::= no-literal-term iri term "."`_ <br>
_`no-literal-term    ::= iri | bnode | quoted-triple-term`_ <br>
_`term               ::= no-literal-term | literal`_ <br>
_`quoted-triple-term ::= "<<" no-literal-term iri term ">>"`_

Terms are denoted by `r`, triples by `t`, and graphs by `g`.<br/>
Given a triple or quoted triple term `a`, we denote the subject, predicate, object of `a` as `a.s`, `a.p`, `a.o` respectively.

## SEMANTICS:

An RDF-star interpretation `I` is a structure:

* `I` = < \< \< `IR`, `IP`, `IS`, `IL`, `IEXT` \>, `IT` \>, <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;\< \< `IR`, `IP`, <code>IS<sub>1</sub></code>, <code>IL<sub>1</sub></code>, <code>IEXT<sub>1</sub></code> \>, <code>IT<sub>1</sub></code> \>, <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;\< \< `IR`, `IP`, <code>IS<sub>2</sub></code>, <code>IL<sub>2</sub></code>, <code>IEXT<sub>2</sub></code> \>, <code>IT<sub>2</sub></code> \>, ...} > <br/>

such that:

* <`IR`, `IP`, `IS`, `IL`, `IEXT`> is a RDF 1.1 simple interpretation.
* <`IR`, `IP`, <code>IS<sub>i</sub></code>, <code>IL<sub>i</sub></code>, <code>IEXT<sub>i</sub></code>> is a RDF 1.1 simple interpretation.
* `IT` is a mapping from `IRxIPxIR` to `IR`, <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;such that: ∀ <x,y,z> ∈ dom(`IT`). <x,z> ∈ `IEXT`(y).
* <code>IT<sub>i</sub></code> is a mapping from `IRxIPxIR` to `IR`, <br/>
  &nbsp;&nbsp;&nbsp;&nbsp;such that: ∀ <x,y,z> ∈ dom(<code>IT<sub>i</sub></code>). <x,z> ∈ <code>IEXT<sub>i</sub></code>(y). <br/>

<p>


* `A`, <code>A<sub>i</sub></code> are mappings from _blank nodes_ to `IR`.

### Three Semantics:

Given `I` and `A`, `[I+A]` is a function defined over _RDF-star terms_ and _RDF-star triples_ as follows.

* <code>\[I+A\](r) = \[I<sub>0</sub>+A<sub>0</sub>\](r)</code>
* <code>\[I<sub>i</sub>+A<sub>j</sub>\](r) = IL<sub>i</sub>(r)</code>    if `r` is a _literal_
* <code>\[I<sub>i</sub>+A<sub>i</sub>\](r) = IS<sub>i</sub>(r)</code>    if `r` is a _IRI_
* <code>\[I<sub>i</sub>+A<sub>j</sub>\](r) = A<sub>j</sub>(r)</code>     if `r` is a _blank node_
* <code>\[I<sub>0</sub>+A<sub>0</sub>\](r) = IT<sub>0</sub>(<\[I<sub>0</sub>+A<sub>0</sub>\](r.s),\[I<sub>0</sub>+A<sub>0</sub>\](r.p),\[I<sub>0</sub>+A<sub>0</sub>\](r.o)>)</code>    if `r` is a top-level _quoted triple term_
* <code>\[I<sub>i</sub>+A<sub>0</sub>\](r) = IT<sub>1</sub>(<\[I<sub>1</sub>+A<sub>0</sub>\](r.s),\[I<sub>1</sub>+A<sub>0</sub>\](r.p),\[I<sub>1</sub>+A<sub>0</sub>\](r.o)>)</code>    if `r` is a CG _quoted triple term_
* <code>\[I<sub>i</sub>+A<sub>0</sub>\](r) = IT<sub>2</sub>(<\[I<sub>0</sub>+A<sub>0</sub>\](r.s),\[I<sub>0</sub>+A<sub>0</sub>\](r.p),\[I<sub>0</sub>+A<sub>0</sub>\](r.o)>)</code>    if `r` is a CG TEP _quoted triple term_

<p>


* `[I+A](t) = TRUE` if and only if<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;`<[I+A](t.s),[I+A](t.o)> ∈ IEXT(IS(t.p))`

<p>


* `[I+A](g) = TRUE`     iff  ` ∀ t ∈ g . [I+A](t) = TRUE`

An interpretation `I` is called a _model_ for `g` if there exists `A` such that `[I+A](g) = TRUE`.

Simple entailment: `g ⊨ g'` iff `models(g) ⊆ models(g')`.

(A review of the standard semantics of RDF 1.0: [[semantics of RDF.pdf](https://github.com/w3c/rdf-star-wg/files/11849881/semantics.of.RDF.pdf)](https://github.com/w3c/rdf-star-wg/files/11849881/semantics.of.RDF.pdf)).


## DIFFERENT INTERPRETATION OF QUOTED TRIPLES:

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

  - The “asserted semantics” above corresponds to transparent IRIs, BNodes, Literals in the asserted world - this captures the representation of n-ary relations:

    ```
    << :john :teaches :cs101 >> 
        rdf:type :teaching ; 
        dct:Location  dbr:Stanford_University .
    ```

  - The non-TEP case of the CG spec corresponds to opaque IRIs and Literals, transparent BNodes, in one alternative world (say, <code>IEXT<sub>CG</sub></code>):

    ```
    << dbr:Linköping dbo:populationTotal "104232"^^xsd::nonNegativeInteger >>
        :type rdf-star:triple ;
        :source <https://dbpedia.org/data/Linköping.ttl> .
    ```

  - The TEP case of the CG spec corresponds to transparent IRIs, Literals, BNodes, in one alternative world (say, <code>IEXT<sub>CG_TEP</sub></code>):

    ```
    :measuredOn rdf:type rdf-star:TransparencyEnablingProperty .
    << dbr:Linköping dbo:populationTotal "104232"^^xsd::nonNegativeInteger >>
        :type rdf-star:statement ;
        :measuredOn "2010-12-31"^^xsd:date .
    ```