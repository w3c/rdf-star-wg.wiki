Minutes: https://www.w3.org/2024/09/13-rdf-star-minutes.html

Discussion topic: `rdf:ReificationProperty`

Issue for discussing the text on this wiki page: [rdf-star-wg/issues/127](https://github.com/w3c/rdf-star-wg/issues/127)

Enrico's "alternative-baseline" defines `rdf:ReificationProperty` -- https://github.com/w3c/rdf-star-wg/wiki/RDF-star-%22alternative-baseline%22#metamodelling-entailment-patterns-and-axiomatic-triples.

Notes:

1. We could have "best practice" text to show how to use `rdf:reifies` providing best practice to the user.

1. There seem to be only two general approaches to `rdf:reifies`. 
   1. We allow for other properties and use the [metamodel proposal](https://github.com/w3c/rdf-star-wg/wiki/RDF-star-%22alternative-baseline%22#metamodelling-entailment-patterns-and-axiomatic-triples) defining `rdf:ReificationProperty`.
   1. `rdf:reifies` must be used when the object is a triple term. `rdf:reifies` is a distinguished property in some way. This could be extended to fixed set of properties in class `rdf:ReificationProperty`.

1. [RDF Concepts, section "Triples"](https://www.w3.org/TR/rdf12-concepts/#section-triples) currently [has a text note](https://www.w3.org/TR/rdf12-concepts/#h-note-2):

| RDF Concepts |
| :----------- |
| Every [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) with a [triple term](https://www.w3.org/TR/rdf12-concepts/#dfn-triple-term) as its object SHOULD use http://www.w3.org/1999/02/22-rdf-syntax-ns#reifies (rdf:reifies) as its [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate). Every [triple](https://www.w3.org/TR/rdf12-concepts/#dfn-rdf-triple) whose [object](https://www.w3.org/TR/rdf12-concepts/#dfn-object) is not a [triple term](https://www.w3.org/TR/rdf12-concepts/#dfn-triple-term) SHOULD NOT use http://www.w3.org/1999/02/22-rdf-syntax-ns#reifies (rdf:reifies) as its [predicate](https://www.w3.org/TR/rdf12-concepts/#dfn-predicate).|

---

**Links** newest first:

- [RDF-star "alternative baseline"](https://github.com/w3c/rdf-star-wg/wiki/RDF-star-%22alternative-baseline%22#metamodelling-entailment-patterns-and-axiomatic-triples)
- [RDF star "minimal baseline"](https://github.com/w3c/rdf-star-wg/wiki/RDF-star-%22minimal-baseline%22)

