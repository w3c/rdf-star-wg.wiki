# Versions of The RDF Abstract Syntax [DRAFT]

> [!Warning]
> This is a basis for discussion, and does not represent the current [baseline](https://github.com/w3c/rdf-star-wg/wiki/RDF-star-%22minimal-baseline%22).

In a pseudo-BNF where:
* Terminals begin with an upper-case character.
* Exclusions are allowed (using `≠` or `∉`).

## RDF 1.1

Regular:

    graph                 ::= triple*
    triple                ::= namedNode IRI object
    namedNode             ::= IRI | BlankNode
    object                ::= namedNode | Literal

Generalized (*non-normative*; may be used to represent results of entailment):

    graph                 ::= triple*
    triple                ::= node node node
    node                  ::= IRI | BlankNode | Literal

This generalized abstract syntax provides the space for entailed facts, such as literals as subjects with its datatype as an `rdf:type`, and for inverses of relationships turning literal objects to subjects.

## RDF 1.2

Agreed baseline (allows ill-formed; normative but incomplete?):

    graph                 ::= triple*
    triple                ::= namedOrTriple IRI object
    namedOrTriple         ::= namedNode | triple
    namedNode             ::= IRI | BlankNode
    object                ::= namedOrTriple | Literal

Allows triples as subjects and objects (called triple terms).

Well-formed  (*normative*):

    graph                 ::= triple*
    triple                ::= ( namedNode regularPredicate object ) |
                              ( namedNode rdf:reifies triple )
    regularPredicate      ::= IRI ≠ rdf:reifies
    namedNode             ::= IRI | BlankNode
    object                ::= namedNode | Literal

Only allows triples as objects of `rdf:reifies`.

Generalized (*non-normative*; may be used to represent results of entailment):

    graph                 ::= triple*
    triple                ::= node node node
    node                  ::= IRI | BlankNode | Literal | triple

### Alternative basis for RDF 1.2

> [!Note]
> 1. *Opinion* (held by @niklasl): Triple terms adds complexity, due to the now recursive definition of a triple.
> 2. *Motivation*: Only add as little as is necessary, since taking away what is added is a breaking change.
> 3. Claim: Triples as objects are deemed necessary to have a fixed point *reference* to the relationship it denotes.
> 4. Claim: No [use cases](https://github.com/w3c/rdf-ucr/) require descriptions using triples as subjects.
> 5. Claim: The triple term denotes the abstract logical relationship, not any particular concretization thereof. Apart from problems of what the relationship *itself* is, using this practically leads to the [seminal example problem](https://www.w3.org/2021/12/rdf-star.html#the-seminal-example).
> 6. Claim: The abstract relationship *does* have properties (a type and its constituent subject, predicate and object). An RDF semantics should be defined for that (entailing four triples). But just as with the RDF entailment rules for literals, this can be represented in the *generalized* abstract syntax. 
> 7. Conclusion: Only add triples as objects.
>
> Concrete alternative:
> ```
>    graph                 ::= triple*
>    triple                ::= namedNode IRI object
>    namedNode             ::= IRI | BlankNode
>    object                ::= namedNode | Literal | triple
> ```
> Allows triples as objects (called triple terms).
>
> The *generalized* abstract syntax provides the space for entailed facts, such as inverses of `rdf:reifies`.


### Potential Extensions

> [!WARNING]
> These may conflict with irregular uses in the wild.

Well-formed including type-well-formed (*non-normative*):

    graph                 ::= triple*
    triple                ::= ( namedNode regularPredicate object ) |
                              ( namedNode rdf:reifies triple ) |
                              ( namedNode rdf:type namedNode )
    regularPredicate      ::= IRI ∉ {rdf:reifies, rdf:type}
    namedNode             ::= IRI | BlankNode
    object                ::= namedNode | Literal

Prohibits literals as types.

Well-formed including type-well-formed (*non-normative*) and list-well-formed (*non-normative*):

    graph                 ::= triple*
    triple                ::= ( namedNode regularPredicate object ) |
                              ( namedNode rdf:reifies triple ) |
                              ( namedNode rdf:type namedNode ) |
                              ( BlankNode rdf:first object ) |
                              ( BlankNode rdf:rest object )
    regularPredicate      ::= IRI ∉ {rdf:reifies, rdf:type, rdf:first, rdf:rest}
    namedNode             ::= IRI | BlankNode
    object                ::= namedNode | Literal

Also prohibits RDF collections with named cons-pairs. Does not cover all rules for list-well-formed (that would require an additional functional restriction on those predicates).
