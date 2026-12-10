# gUFO-DITA 1.3

A gUFO specification ontology of Darwin Information Typing Architecture (DITA) Version 1.3, OASIS Standard, 17 December 2015. Namespace `https://hiltonroscoe.com/ns/gufo/dita13#`. Turtle prefix `dita`.

The tracked pins are Part 0 Overview and Part 1 Base Edition. The pinned HTML is in `references/`. Part 2 and Part 3 are other editions, not corrigenda. Errata are not in the pin list. The clause map is `docs/clause-map.md`.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Java and the PowerShell scripts are MIT (`LICENSE`).

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. The spine declares `cov:clauseNumber` and does not import the vocabulary. `ci/upstream.lock` tracks `gufo-coverage`, `gufo-harness`, and `gufo-markup` at `main`. Callers of `gufo-ci` use `@main`.

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies the markup import. Citation records in `ontology/references.ttl` stay out of the reasoner.

Definitions in the Turtle are original wording. `dita:specQuote` is declared and unused. Event-B source, when a machine is added, is Camille text. This repository does not commit Rodin saves.

```
references/                    pinned Part 0 and Part 1 HTML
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
