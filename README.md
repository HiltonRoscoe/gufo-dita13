# gUFO-DITA 1.3

A gUFO specification ontology of Darwin Information Typing Architecture (DITA) Version 1.3, OASIS Standard, 17 December 2015. Namespace `https://hiltonroscoe.com/ns/gufo/dita13#`. Turtle prefix `dita`.

The tracked pins are Part 0 Overview and Part 1 Base Edition. The pinned HTML is in `references/`. Part 2 and Part 3 are other editions, not corrigenda. Errata are not in the pin list. The clause map is `docs/clause-map.md`.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Java and the PowerShell scripts are MIT (`LICENSE`).

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. The spine declares `cov:clauseNumber` and does not import the vocabulary. `ci/upstream.lock` tracks `gufo-coverage`, `gufo-harness`, and `gufo-markup` at `main`. Callers of `gufo-ci` use `@main`.

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies the markup import. Citation records in `ontology/references.ttl` stay out of the reasoner.

Definitions in the Turtle are original wording. `dita:specQuote` is declared and unused. The ontology text remains CC BY 4.0. Event-B source is Camille text. This repository does not commit Rodin saves.

## Event-B

Read with `skills/eventb-spec-reading/SKILL.md` against DITA Version 1.3, OASIS Standard, 17 December 2015, Part 0 and Part 1, under `references/`. The gate unions `ontology/foundational.ttl`, `ontology/elements.ttl`, `ontology/attributes.ttl`, and `ontology/conformance.ttl`. That union is not the closure. None of those four documents imports another. `ontology/alignment.ttl` states `markup:alignsWith` and is not an import. `ontology/references.ttl` records citations and is not an import.

A leaf with `cov:addressedBy` takes its closure from the document that declares the addressed term. Two addressed terms in two of those documents, with neither importing the other, are recorded, and the rationale names both document IRIs. A leaf with no `cov:addressedBy` has a closure only when a class in one of those documents carries the same `cov:clauseNumber`. No class does. Those leaves have no closure document. The coverage rationale that names a nearest class is not `cov:addressedBy`, and this reading does not choose that class's document in order to reach it.

The one machine is the pull in clause 2.4.2.1. The leaf `conref` addresses only `dita:ContentReference`, declared on the spine `https://hiltonroscoe.com/ns/gufo/dita13#`. That document imports gUFO and markup, so `dita:ProcessingRun`, `dita:Element`, `dita:TopicDocument`, and `dita:MapDocument` are in the closure. The referencing element is a placeholder, and the referenced content is then rendered in its place. The phase is machine state. The content reference stays a relator. A bare fragment does not enable the event. A range renders in the same place and is the flag refinement. The start and the end sharing a type is a classification and stays in OWL. A push renders the referencing element before, after, or in place of the referenced element, and the conaction attribute chooses which. That attribute is declared only in `https://hiltonroscoe.com/ns/gufo/dita13#attributes`, which the spine does not import, so the push is recorded.

Clause 2.5.3.5 addresses `dita:Attribute` and `dita:ElementType`, both on the spine. The specialization rules are true of the attribute with no before and no after, so they stay in OWL.

Clause 2.4.2.2, clause 2.4.2.3, and the undefined-key leaf each address one spine class and one constraint class. The constraint module does not import the spine. Those sentences are recorded. No machine chooses one of the two documents.

These leaves name an ordered procedure and carry no `cov:addressedBy`. No class carries their clause number, so they have no closure document and no machine: cascading, branch filtering, chunking, conditional processing, key-reference processing other than the undefined-key leaf, generalization, and sort-phrase concatenation. Element inventories, content models, and examples stay the OWL modules. They are not a second development.

`eventb/conref-pull/` is the Camille text. `eventb/conref-pull-coverage.ttl` is the registry. It imports the eventb-coverage vocabulary and does not import the spine. `ci/upstream.lock` and the existing `gufo-ci` callers stay on `main`. The Rodin job is `eventb.yml`, also at `@main`, and it is not a required check.

```
references/                    pinned Part 0 and Part 1 HTML
eventb/conref-pull/            Camille text for the conref pull
eventb/conref-pull-coverage.ttl registry. Not loaded by the gate
ontology/foundational.ttl      spine. Imports gUFO and markup
ontology/elements.ttl          base and ditaval element classes
ontology/attributes.ttl        attribute modes
ontology/conformance.ttl       constraints and the violation situation
ontology/alignment.ttl         markup:alignsWith links. No XML, URI, or BCP 47 import
ontology/references.ttl        citations. Not loaded by the gate
ontology/foundational-abox.ttl one topic document and one map document
ontology/clauses.ttl           extractor sections
ontology/coverage.ttl          one Coverage entry per leaf
ontology/extracted-manifest.txt
ontology/provisions.tsv
cq/                            competency questions the gate executes
docs/clause-map.md             reference rows, written before the class axioms
```

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.
