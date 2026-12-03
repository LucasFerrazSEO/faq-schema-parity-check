**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# faq-schema-parity-check

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`faq-schema-parity-check` is a free, open source tool that compares the
FAQ questions visible in a page's HTML with the `Question` nodes declared
in the JSON-LD `FAQPage`, and flags mismatches in both directions: a
visible question with no match in the schema, and a schema question with
no visible match on the page. It runs locally on an HTML file.

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, under the MIT license. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

The default FAQ section markers are in Portuguese (plus "faq"), and the
tool prints its report in Brazilian Portuguese. You can pass your own
markers with `--marcador-faq`.

## At a glance

| | |
|---|---|
| What it is | Command-line FAQ and FAQPage schema parity checker |
| Who it is for | Editors who keep a visible FAQ and a FAQPage JSON-LD on the same page |
| Problem it solves | A FAQPage schema left outdated after a content edit no longer matches the questions visitors see |
| What it checks | Visible FAQ questions (H2 to H4 ending in ?), Question nodes of the FAQPage (mainEntity or hasPart), mismatches in both directions |
| Input | Published HTML file with the visible FAQ and the JSON-LD |
| Output | Terminal report, exit code 0 with full parity, 1 on any mismatch, 2 when nothing can be read |
| Requirements | Python 3.9+, standard library only |
| Runs on | Locally, on an HTML file |
| Report language | Brazilian Portuguese (default FAQ markers in Portuguese, adjustable with `--marcador-faq`) |
| Related surfaces | Google rich results |
| Limitations | It depends on a recognizable FAQ section heading and does not validate the answer content |
| License | MIT |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| How to cite | `Cite this repository` (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [Background](#background)
- [What it checks](#what-it-checks)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Methodology](#methodology)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Background

This mismatch can keep a `FAQPage` from producing a rich result in Google
(Google checks whether the marked-up text matches what the visitor sees).
It can also lead an AI to cite, as an answer, a question that no longer
exists in the visible text. A schema left outdated after a content edit
is a silent bug that only shows up when someone audits both layers
together.

## What it checks

1. **Visible.** Headings (H2 to H4) ending in "?", found after a section
   heading such as "Perguntas frequentes" or "FAQ".
2. **Schema.** The `name` of each `Question` node referenced by the
   `mainEntity` or `hasPart` of a `FAQPage` node in the JSON-LD of the
   same page.
3. It compares both lists by normalized text and reports both sides of
   the mismatch.

## Requirements

Python 3.9 or newer. Standard library only, no external dependencies.

## Installation

```bash
git clone https://github.com/LucasFerrazSEO/faq-schema-parity-check.git
cd faq-schema-parity-check
```

## Usage

**1. Run it on the published HTML of the page.** The file needs both the
visible FAQ and the JSON-LD.

```bash
python faq_schema_parity_check.py pagina.html
```

**2. Read the report.** A real example, from a page with one visible
question missing from the schema and one schema question that no longer
exists in the text:

```
=== faq-schema-parity-check: faq.html ===
visíveis: 2 | no schema: 2

  ATENÇÃO  visível na página, ausente no FAQPage: "Quanto tempo demora?"
  ATENÇÃO  no FAQPage, ausente na página visível: "Vocês atendem em BH?"
```

Each ATENÇÃO (warning) line says which side is missing the question:
either the schema is outdated, or the visible text gained a new question
that the schema did not follow.

The exit code is 0 when there is full parity, 1 when there is any
mismatch, and 2 when the file cannot be read or no question is found on
either side.

**3. Adjust the FAQ section marker** if your site uses a heading other
than the defaults ("perguntas frequentes", "faq" and "dúvidas
frequentes"). Separate markers with commas.

```bash
python faq_schema_parity_check.py pagina.html --marcador-faq "perguntas frequentes,faq,dúvidas comuns"
```

## FAQ

**Is faq-schema-parity-check really free?**
Yes. It is open source under the MIT license.

**Does the tool fix the schema automatically?**
No. It only flags the mismatch. Deciding whether to fix the visible text
or the schema is an editorial call, not a mechanical one.

**Does it work if I do not have a section called "Perguntas frequentes"?**
Yes, as long as you pass the right heading with `--marcador-faq`. Without
a recognized marker, the tool does not know where the visible FAQ section
starts.

## Limitations

It depends on the visible FAQ section being marked by a recognizable
heading. The default covers "perguntas frequentes", "faq" and "dúvidas
frequentes"; add your site's variants with `--marcador-faq`. It does not
validate the answer content, only the presence and the text of the
question.

## Methodology

This is a generalization of a parity check used since 2026 in the
editorial process of [lucasferrazseo.com](https://lucasferrazseo.com),
where a FAQ edited without updating the schema used to be a recurring
bug.

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [O que é schema markup (dados estruturados)?](https://lucasferrazseo.com/glossario/schema-markup/) (glossary entry, Lucas Ferraz SEO): what schema markup is, its types, how to test it and what changed with the end of the FAQ rich result.
- [O que colocar no FAQ do site para o cliente chegar ao WhatsApp já decidido](https://lucasferrazseo.com/blog/sites-para-empresas/faq-do-site/) (article on the Lucas Ferraz SEO blog): what questions to put in a service business FAQ: price, timeline and service area.
- [O que se sabe sobre schema markup e IA em 2026](https://lucasferraz.com/blog/schema-markup-e-citacao-por-ia/) (article on lucasferraz.com): what Google, Microsoft and published measurements say about structured data and AI answers.

## Related repositories

Other open source repositories by the same author:

- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check): CLI that validates a JSON-LD @graph: duplicate @id, dangling references, isolated nodes.
- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check): Audit of Organization and Person sameAs in JSON-LD: dead profiles, duplicates, Wikidata cross-check.
- [structured-data-json-ld](https://github.com/LucasFerrazSEO/structured-data-json-ld): JSON-LD templates organized by type of website and page, each a complete @graph.
- [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br): JSON-LD templates for Brazilian businesses and publishers.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI that checks heading hierarchy: single H1, no skipped levels, empty headings.

## Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/LucasFerrazSEO/faq-schema-parity-check/issues).

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

MIT. See [LICENSE](LICENSE).
