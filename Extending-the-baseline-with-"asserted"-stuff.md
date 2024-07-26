# Proposal to have "asserted" stuff (DRAFT 2024.07.26)

Let's keep the name rdf:reifies for what has been called also _annotation_.

And let's add a new property rdf:instantiates for what has been called also _qualification_, _edge_, etc

You can extend the well-formed syntax as follows:

    triple           ::=  ... | ( reifier rdf:instantiates tripleTerm )
    atomicPredicate  ::=  iri_but_rdf:reifies_and_rdf:instantiates

and extend the interpretation of a triple if the predicate is rdf:instantiates to enforce the "assertion" of the triple term (sorry about the sloppy terminology, but the definition below is unambiguous) as follows:

    [I+A](t) = TRUE   iff   <[I+A](t.s), [I+A](t.o)> ∈ IEXT([I+A](t.p)) and
                            [I+A](t.o) = TRUE    if   t.p = rdf:instantiates
