[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# faq-schema-parity-check

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`faq-schema-parity-check` é uma ferramenta gratuita e de código aberto que
compara as perguntas de FAQ visíveis no HTML de uma página contra os nós
`Question` declarados no `FAQPage` do JSON-LD, e aponta divergência nos
dois sentidos: pergunta visível sem par no schema, pergunta no schema sem
par visível na página. Roda localmente, sobre um arquivo HTML.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença MIT. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

## Resumo rápido

| | |
|---|---|
| O que é | Verificador de paridade entre o FAQ e o schema FAQPage em linha de comando |
| Para quem é | Editores que mantêm um FAQ visível e um JSON-LD FAQPage na mesma página |
| Problema que resolve | Schema FAQPage desatualizado depois de uma edição de conteúdo deixa de bater com as perguntas que o visitante vê |
| O que verifica | Perguntas visíveis do FAQ (H2 a H4 terminados em ?), nós Question do FAQPage (mainEntity ou hasPart), divergências nos dois sentidos |
| Entrada | Arquivo HTML publicado com o FAQ visível e o JSON-LD |
| Saída | Relatório no terminal, código de saída 0 com paridade total, 1 com qualquer divergência, 2 quando nada pode ser lido |
| Requisitos | Python 3.9+, só biblioteca padrão |
| Onde roda | Localmente, sobre um arquivo HTML |
| Idioma do relatório | Português do Brasil (marcadores padrão da seção de FAQ em português, ajustáveis com `--marcador-faq`) |
| Superfícies relacionadas | Resultados avançados do Google |
| Limitações | Depende de um heading reconhecível na seção de FAQ e não valida o conteúdo das respostas |
| Licença | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Como citar | `Cite this repository` (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Contexto](#contexto)
- [O que a ferramenta verifica](#o-que-a-ferramenta-verifica)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Uso](#uso)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Método e origem](#método-e-origem)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Contexto

Essa divergência pode impedir um `FAQPage` de gerar rich result no Google
(o Google confere se o texto marcado bate com o que a pessoa vê). Também
pode levar uma IA a citar como resposta uma pergunta que já não existe
mais no texto visível. Schema desatualizado depois de uma edição de
conteúdo é um bug silencioso, que só aparece quando alguém audita as duas
camadas juntas.

## O que a ferramenta verifica

1. **Visível.** Headings (H2 a H4) terminando em "?", localizados depois
   de um heading de seção como "Perguntas frequentes" ou "FAQ".
2. **Schema.** Os `name` de cada nó `Question` referenciado pelo
   `mainEntity` ou `hasPart` de um nó `FAQPage` no JSON-LD da mesma
   página.
3. Compara as duas listas por texto normalizado e reporta os dois lados
   da divergência.

## Requisitos

Python 3.9 ou mais recente. Só biblioteca padrão, sem dependência
externa.

## Instalação

```bash
git clone https://github.com/LucasFerrazSEO/faq-schema-parity-check.git
cd faq-schema-parity-check
```

## Uso

**1. Rode contra o HTML publicado da página.** O arquivo precisa ter tanto
o FAQ visível quanto o JSON-LD.

```bash
python faq_schema_parity_check.py pagina.html
```

**2. Leia o relatório.** Exemplo real, de uma página com uma pergunta
visível fora do schema e uma pergunta no schema que não existe mais no
texto:

```
=== faq-schema-parity-check: faq.html ===
visíveis: 2 | no schema: 2

  ATENÇÃO  visível na página, ausente no FAQPage: "Quanto tempo demora?"
  ATENÇÃO  no FAQPage, ausente na página visível: "Vocês atendem em BH?"
```

Cada linha de ATENÇÃO já diz de que lado está a falta: se é o schema que
ficou desatualizado, ou se é o texto visível que ganhou uma pergunta nova
sem o schema acompanhar.

O código de saída é 0 com paridade completa, 1 quando há qualquer
divergência e 2 quando o arquivo não pode ser lido ou nenhuma pergunta é
encontrada em nenhum dos lados.

**3. Ajuste o marcador de seção de FAQ**, se o seu site usa um heading
diferente dos padrões ("perguntas frequentes", "faq" e "dúvidas
frequentes"). Separe os marcadores por vírgula.

```bash
python faq_schema_parity_check.py pagina.html --marcador-faq "perguntas frequentes,faq,dúvidas comuns"
```

## Perguntas frequentes

**faq-schema-parity-check é realmente grátis?**
Sim, código aberto sob licença MIT.

**A ferramenta corrige o schema automaticamente?**
Não. Só aponta a divergência; decidir se corrige o texto visível ou o
schema é editorial, não mecânico.

**Funciona sem eu ter uma seção chamada "Perguntas frequentes"?**
Funciona, desde que você informe o heading certo com `--marcador-faq`.
Sem um marcador reconhecido, a ferramenta não sabe onde a seção de FAQ
visível começa.

## Limitações

Depende de a seção de FAQ visível estar marcada por um heading
reconhecível. O padrão cobre "perguntas frequentes", "faq" e "dúvidas
frequentes"; adicione variantes do seu site com `--marcador-faq`. Não
valida o conteúdo da resposta, só a presença e o texto da pergunta.

## Método e origem

Generalização de uma checagem de paridade usada desde 2026 no processo
editorial de [lucasferrazseo.com](https://lucasferrazseo.com), onde um
FAQ editado sem atualizar o schema já foi bug recorrente.

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [O que é schema markup (dados estruturados)?](https://lucasferrazseo.com/glossario/schema-markup/) (verbete do glossário da Lucas Ferraz SEO): o que é schema markup, os tipos, como testar e o que mudou com o fim do resultado rico de FAQ.
- [O que colocar no FAQ do site para o cliente chegar ao WhatsApp já decidido](https://lucasferrazseo.com/blog/sites-para-empresas/faq-do-site/) (artigo do blog da Lucas Ferraz SEO): quais perguntas colocar no FAQ de uma empresa de serviço: preço, prazo e região.
- [O que se sabe sobre schema markup e IA em 2026](https://lucasferraz.com/blog/schema-markup-e-citacao-por-ia/) (artigo no lucasferraz.com): o que o Google, a Microsoft e as medições publicadas dizem sobre dados estruturados e respostas de IA.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check): CLI que valida um @graph JSON-LD: @id duplicado, referência solta, nó isolado.
- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check): Auditoria do sameAs de Organization e Person no JSON-LD: perfis mortos, duplicados, conferência no Wikidata.
- [structured-data-json-ld](https://github.com/LucasFerrazSEO/structured-data-json-ld): Modelos de JSON-LD organizados por tipo de site e de página, cada um com um @graph completo.
- [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br): Modelos de JSON-LD para negócios e publishers brasileiros.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI que confere a hierarquia de headings: H1 único, sem nível pulado, sem heading vazio.

## Como contribuir

Relatos de erro e sugestões são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/faq-schema-parity-check/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
