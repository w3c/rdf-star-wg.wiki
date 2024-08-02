# Extending the baseline with "asserted" stuff (DRAFT 2024.08.02)

We extend the syntax and semantics of the [baseline](https://github.com/w3c/rdf-star-wg/wiki/RDF-star-%22working-baseline%22) by adding a new property `rdf:asserts`, which has been called also `rdf:states`. 

Along this line, somebody proposes to change the name of `rdf:reifies` to `rdf:describes`, but by now we assume not to change the name in the baseline; a discussion about names in this extension may be necessary.

We extend the _well-formed syntax_ as follows:

    tripleStructure  ::=  ... | ( reifier rdf:asserts tripleTerm )

and extend the interpretation of a triple if the predicate is `rdf:asserts`, in order to enforce the truth of the triple associated to the triple term as follows:

    [I+A](t) = TRUE   iff   <[I+A](t.s), [I+A](t.o)> ∈ IEXT([I+A](t.p)) and
                            [I+A](t.o) = TRUE    if   t.p = rdf:asserts

### Observations

    :a rdf:asserts <<(:s :p :o)>> .
      entails
    :s :p :o .
    
    :a rdf:asserts <<(:s :p :o)>> .
      is equivalent to
    :a rdf:asserts <<(:s :p :o)>> .
    :s :p :o .

It has been suggested that the mapping between [RDF-star and LPGs](https://github.com/w3c/rdf-star-wg/wiki/RDF-star-and-LPGs) should use `rdf:asserts` instead `rdf:reifies`.

It has been suggested that this extension could be more suitable to extend RDFS and not RDF, since reasoning is needed to complete the graph.

It has been suggested that `rdf:asserts rdfs:subPropertyOf rdf:reifies` should hold in RDFS.