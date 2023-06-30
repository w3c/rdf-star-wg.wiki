### SYNTAX:

_graph ::= *(triple) <br/>_
_triple ::= no-literal-term iri term "."<br/>_
_no-literal-term ::= iri | bnode | quoted-triple-term<br/>_
_term ::= no-literal-term | literal<br/>_
_quoted-triple-term::= "<<" no-literal-term iri term ">>"<br/>_

### SEMANTICS:

A RDF-star "enrico" interpretation `I` is a structure consisting of `(IR, IP, IS, IL, IEXT, IT, ISi, ILi, IEXTi)` such that:

* `(IR, IP, IS, IL, IEXT)` is a RDF 1.1 simple interpretation.
* `IT` is a mapping from `IRxIPxIR` to `IR`.
* `ISi`, `ILi`, `IEXTi` are  families of `IS`, `IL`, `IEXT` mappings.

`A` is a mapping from _blank nodes_ to `IR`; `Ai` is a family of `A` mappings.

Given `I` and `A`, `[I+A]` is a function defined over _RDF-star terms_ and _RDF-star triples_ as follows.

* `[I+A](r) = IL(r)`    if `r` is a _literal_
* `[I+A](r) = IS(r)`    if `r` is a _IRI_
* `[I+A](r) = A(r)`     if `r` is a _blank node_
* `[I+A](r) = IT(<[I+A](r.1),[I+A](r.2),[I+A](r.3)>)`    if `r` is a _quoted RDF-star triple_ 
  <br/>

* `[I+A](t) = TRUE` if<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;`<IS(t.2),IS(rdf-star:TEP)> ∈ IEXT(IS(rdf:type))` and<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;`<[I+A](t.1),[I+A](t.3)> ∈ IEXT(IS(t.2))`
* `[I+A](t) = FALSE`    otherwise
  <br/>

* `[I+A](g) = TRUE`     iff  ` ∀ t ∈ g . [I+A](t) = TRUE`

<br/>

An interpretation `I` is called a _model_ for `g` if there exists `A` such that `[I+A](g) = TRUE`.

Entailment: `g ⊨ g'` iff `models(g) ⊆ models(g')`.

### NOTATION

Given a _n_-tuple `a`, we denote the _i_-th component of the tuple (for _i_=1...n) as `a.i`.

### INTERPRETATION OF QUOTED TRIPLES:

### Triple:
  - true in the asserted world (same Iext)
  - true in a different world
    - distinct world for each occurrence (Iext-i)
    - special worlds (Iext-j) - e.g., syntactic (Iext-syntax)

### IRI:
  - transparent (same Is)
  - opaque
    - fully opaque: distinct Is-i for each occurrence
    - locally opaque: distinct Is-j associated to each special world

### Bnodes:
  - transparent (same A)
  - opaque
    - fully opaque: distinct A-i for each occurrence
    - locally opaque: distinct A-j associated to each special world

### Literals:
  - transparent (same IL)
  - opaque
    - fully opaque: distinct IL-i for each occurrence
    - locally opaque: distinct IL-j associated to each special world

A review of the semantics of RDF: [semantics of RDF.pdf](https://github.com/w3c/rdf-star-wg/files/11849881/semantics.of.RDF.pdf)
