# DITA 1.3 clause map

Edition: Darwin Information Typing Architecture (DITA) Version 1.3, OASIS Standard, 17 December 2015.

The pin list in HiltonRoscoe/formalize-everything records two crawler seeds and no family row:

- Part 0 Overview: `http://docs.oasis-open.org/dita/dita/v1.3/os/part0-overview/dita-v1.3-os-part0-overview.html`
- Part 1 Base Edition: `http://docs.oasis-open.org/dita/dita/v1.3/os/part1-base/dita-v1.3-os-part1-base.html`

Those covers are the tracked documents. The pinned bytes are the OASIS HTML those covers publish: the Part 1 HTML package (481 files) and, from Part 0, the cover plus the overview chapter that the Part 1 package does not contain. Overlapping introduction chapters are taken from the Part 1 package so each extractor id is the clean OASIS bytes. CDN injection was removed from the two Part 0 files before commit. Part 2 Technical Content and Part 3 All-Inclusive are other editions, not corrigenda. Errata 01 and 02 are not in the pin list and are not axiomatized.

`ontology/clauses.ttl` is every extractor section. `ontology/coverage.ttl` is one entry per leaf. A leaf is a section with no child section in that file. Twelve extractor ids occur in more than one file; one clause individual keeps that id, and it is a leaf when any occurrence is a leaf.

## Reference rows

These rows were fixed before the class axioms. The same text is the comment at the top of `ontology/foundational.ttl`.

| Row | Cited edition | Decision |
| --- | --- | --- |
| gUFO, markup | not bibliographic rows | Spine imports only `http://purl.org/nemo/gufo#` and `https://hiltonroscoe.com/ns/gufo/markup#`. |
| RFC 2119, March 1997 | requirement-levels models BCP 14 (RFC 2119 as clarified by RFC 8174) | T2. Citation. No import. Keyword classes are not redeclared. |
| RFC 3986, STD 66, January 2005 | same edition string on `https://hiltonroscoe.com/ns/gufo/uri#` | T2. `uri:URI` requires a character sequence that matches the generic URI syntax. A DITA address may be a relative reference or a key reference. Not an import. Not a subclass. `dita:Address` aligns with `uri:URI`. |
| RFC 5646, September 2009 | `https://hiltonroscoe.com/ns/gufo/bcp47#` also models RFC 4647 (September 2006) | T2. Citation. `dita:LanguageTag` aligns with `bcp47:LanguageTag`. |
| XML 1.0 Fifth Edition, 26 November 2008 | `https://hiltonroscoe.com/ns/gufo/xml#` | T2. Fifth Edition character rules (NEL, C0 controls) are false of a DITA document that is XML 1.1. The base edition cites both XML editions and does not pick one. Not an import. Not a subclass. |
| XML 1.1 Second Edition, 16 August 2006 | `https://hiltonroscoe.com/ns/gufo/xml11#` | T2. XML 1.1 character rules are false of a DITA document that is XML 1.0. Alignment only. |
| Namespaces in XML 1.0 (8 December 2009) and 1.1 (16 August 2006) | non-normative | T4. DITA elements are not in a namespace. The architecture-version attribute uses `http://dita.oasis-open.org/architecture/2005/`. No import. |
| XSD 1.0 Second Edition (28 October 2004), ISO 8601 3rd edition (12 December 2004), MathML 3.0 (10 April 2014), Schematron, CIQ 3.0, RELAX NG, SVG, XHTML, XPointer, XSL, XSLT | non-normative | T4. Citation only. No classes. ISO 8601 is cited and not axiomatized. |
| Part 2 and Part 3 | other editions of 17 December 2015 | T4. Not `markup:amends`. No technical-content or learning class. |
| Grove, XDM, XPath functions, serialization | not dependencies | No import. No classes. |

`markup:alignsWith` is declared only in gufo-markup. `ontology/alignment.ttl` imports markup and does not import XML, URI, or BCP 47. `ontology/references.ttl` imports the citation vocabulary and is not loaded by the gate.

The OASIS standard is an individual of `markup:NormativePublication` and `markup:HostSpecification`. There is no second publication kind. `dita:DitaLanguage` subclasses `markup:FormalLanguage`. Constraints subclass `markup:Constraint`. `dita:DitaViolation` subclasses `markup:Violation`.

## Constructs

| Construct | Class | gUFO |
| --- | --- | --- |
| Base-edition language | `dita:DitaLanguage` | abstract individual |
| Topic, map, and ditabase documents | `dita:TopicDocument`, `dita:MapDocument`, `dita:DitabaseDocument` | subkinds of a functional-complex kind; pairwise disjoint |
| Conforming document | `dita:ConformingDitaDocument` | role |
| Element and element type | `dita:Element`, `dita:ElementType` | kind, and a powertype that categorizes it |
| Each base and ditaval element | `dita:*Element` | subkind and instance of the powertype; subclass of `dita:Element` and of its specialization parent when that parent is in this edition |
| Attribute | `dita:Attribute` and named attribute subkinds | intrinsic-mode kind |
| Address, language tag, key | `dita:Address`, `dita:LanguageTag`, `dita:Key` | abstract individuals |
| Content reference, key binding | `dita:ContentReference`, `dita:KeyBinding` | relators |
| Processor | `dita:Processor` and the aware, specialization-aware, and fully aware subkinds | functional complex |
| Final-form and editing | `dita:FinalFormProcessor`, `dita:EditingProcessor` | roles |
| Processing run | `dita:ProcessingRun` | event |

Content models are ordered grammars in the appendix. OWL 2 DL cannot state those grammars. Those leaves are `recorded`, and the rationale names the element. Cascading, branch filtering, chunking, and sort-phrase concatenation are ordered procedures and are `recorded` for the same reason. Requirement keywords in the terminology section are `recorded` because the requirement-levels edition string does not match RFC 2119, March 1997.

A few requirement sentences are attached by the extractor to a section that has children, so they are not leaves. The rule is still a constraint class (`dita:XmlLangConstraint`, `dita:TopicGroupTitleConstraint`, `dita:CascadingRoleConstraint`, `dita:ConrefAddressResolutionConstraint`), and a child leaf of that file names the class.

## License

The ontology is CC BY 4.0 (`dct:license` on the spine). Java and the PowerShell scripts are MIT.
