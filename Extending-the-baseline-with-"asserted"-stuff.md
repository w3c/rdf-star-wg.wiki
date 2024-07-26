# Proposal to have "asserted" stuff (DRAFT 2024.07.26)

Let's call 

You can enrich the well-formed syntax as follows:

    triple           ::=  ... | ( reifier rdf:instantiates tripleTerm )
    atomicPredicate  ::=  iri_but_rdf:reifies_and_rdf:instantiates

and extend the interpretation of a triple if the predicate is rdf:instantiates as follows:

    [I+A](t) = TRUE   if and only if   <[I+A](t.s), [I+A](t.o)> ∈ IEXT([I+A](t.p)) and
                                       [I+A](t.o) = TRUE    if   t.p = rdf:instantiates
