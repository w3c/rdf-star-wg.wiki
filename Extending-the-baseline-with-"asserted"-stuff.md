# Extending the baseline with "asserted" stuff (DRAFT 2024.08.16)

We can extend the syntax and semantics of the [baseline](https://github.com/w3c/rdf-star-wg/wiki/RDF-star-%22working-baseline%22) by adding a new property `rdf:states`, which has been called also `rdf:asserts`. 

Along this line, somebody proposes to change the name of `rdf:reifies` to `rdf:describes`, but by now we assume not to change the name in the baseline; a discussion about names in this extension may be necessary.

We extend the _well-formed syntax_ as follows:

    tripleStructure  ::=  ... | ( reifier rdf:states tripleTerm )

and extend the interpretation of a triple if the predicate is `rdf:states`, in order to enforce the truth of the triple associated to the triple term as follows:

    [I+A](t) = TRUE   iff   <[I+A](t.s), [I+A](t.o)> ∈ IEXT([I+A](t.p)) and
                            [I+A](t.o) = TRUE    if   t.p = rdf:states

### Facts

    :a rdf:states <<(:s :p :o)>> .
      entails
    :s :p :o .
    
    :a rdf:states <<(:s :p :o)>> .
      is equivalent to
    :a rdf:states <<(:s :p :o)>> .
    :s :p :o .

Given the graph:

    :a1 rdf:reifies <<(:s1 :p1 :o1)>> .
    :a2 rdf:states <<(:s2 :p2 :o2)>> .

the SPARQL query

    SELECT *
    WHERE {?s ?p ?o}

returns:

    ?s    ?p            ?o
    :a1   rdf:reifies   <<(:s1 :p1 :o1)>>
    :a2   rdf:states    <<(:s2 :p2 :o2)>>

while, under the appropriate entailment regime, it returns:

    ?s    ?p            ?o
    :a1   rdf:reifies   <<(:s1 :p1 :o1)>>
    :a2   rdf:states    <<(:s2 :p2 :o2)>>
    :s2   :p2           :o2

### Observations

° It has been suggested that this extension could be more suitable to extend RDFS and not RDF, since reasoning similar to `rdfs:subClassOf` is needed to complete the graph and to support the entailment regime.

° It has been suggested that `rdf:states rdfs:subPropertyOf rdf:reifies.` should hold in RDFS.

° It has been suggested that the mapping between [RDF-star and LPGs](https://github.com/w3c/rdf-star-wg/wiki/RDF-star-and-LPGs) should use `rdf:states` instead `rdf:reifies`; but this introduces the possibly incomprehensible behaviour that distinct edges with the same label (type) between the same node identifiers will correspond to a unique triple in the graph, e.g.,

    :e111 rdf:states <<( :john :worksFor :A )>>.
    :e222 rdf:states <<( :john :worksFor :A )>>.
    :e111 :sal 100K.
    :e222 :sal 200K.

will entail the _unique_ triple in the graph:

    :john :worksFor :A.

° It has been suggested that the _annotation_ syntax in Turtle could be mapped into `rdf:states` instead of `rdf:reifies`.
 