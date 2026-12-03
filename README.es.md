[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# faq-schema-parity-check

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`faq-schema-parity-check` es una herramienta gratuita y de código abierto
que compara las preguntas del FAQ visibles en el HTML de una página con los
nodos `Question` declarados en el `FAQPage` del JSON-LD, y señala las
diferencias en ambas direcciones: una pregunta visible sin correspondencia
en el schema y una pregunta del schema sin correspondencia visible en la
página. Se ejecuta localmente sobre un archivo HTML.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

Los marcadores predeterminados de la sección FAQ están en portugués (además
de "faq"), y la herramienta imprime su informe en portugués de Brasil.
Puedes pasar tus propios marcadores con `--marcador-faq`.

## De un vistazo

| | |
|---|---|
| Qué es | Verificador de paridad entre el FAQ y el schema FAQPage en línea de comandos |
| Para quién es | Editores que mantienen un FAQ visible y un JSON-LD FAQPage en la misma página |
| Problema que resuelve | Un schema FAQPage desactualizado tras una edición del contenido deja de coincidir con las preguntas que ve el visitante |
| Qué verifica | Preguntas visibles del FAQ (H2 a H4 terminados en ?), nodos Question del FAQPage (mainEntity o hasPart), discrepancias en ambos sentidos |
| Entrada | Archivo HTML publicado con el FAQ visible y el JSON-LD |
| Salida | Informe en la terminal, código de salida 0 con paridad total, 1 ante cualquier discrepancia, 2 cuando no se puede leer nada |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Localmente, sobre un archivo HTML |
| Idioma del informe | Portugués de Brasil (marcadores predeterminados de la sección de FAQ en portugués, ajustables con `--marcador-faq`) |
| Superficies relacionadas | Resultados enriquecidos de Google |
| Limitaciones | Depende de un encabezado reconocible en la sección de FAQ y no valida el contenido de las respuestas |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué verifica](#qué-verifica)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

Esta diferencia puede impedir que un `FAQPage` genere un resultado
enriquecido en Google (Google comprueba si el texto marcado coincide con lo
que ve el visitante). También puede llevar a una IA a citar, como
respuesta, una pregunta que ya no existe en el texto visible. Un schema que
queda desactualizado tras una edición del contenido es un error silencioso
que solo aparece cuando alguien audita las dos capas juntas.

## Qué verifica

1. **Visible.** Encabezados (H2 a H4) que terminan en "?", encontrados
   después de un encabezado de sección como "Perguntas frequentes" o "FAQ".
2. **Schema.** El `name` de cada nodo `Question` referenciado por el
   `mainEntity` o el `hasPart` de un nodo `FAQPage` en el JSON-LD de la
   misma página.
3. Compara ambas listas por texto normalizado e informa los dos lados de la
   diferencia.

## Requisitos

Python 3.9 o superior. Solo biblioteca estándar, sin dependencias externas.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/faq-schema-parity-check.git
cd faq-schema-parity-check
```

## Uso

**1. Ejecútala sobre el HTML publicado de la página.** El archivo necesita
tanto el FAQ visible como el JSON-LD.

```bash
python faq_schema_parity_check.py pagina.html
```

**2. Lee el informe.** Un ejemplo real, de una página con una pregunta
visible que falta en el schema y una pregunta del schema que ya no existe en
el texto:

```
=== faq-schema-parity-check: faq.html ===
visíveis: 2 | no schema: 2

  ATENÇÃO  visível na página, ausente no FAQPage: "Quanto tempo demora?"
  ATENÇÃO  no FAQPage, ausente na página visível: "Vocês atendem em BH?"
```

Cada línea ATENÇÃO (advertencia) indica de qué lado falta la pregunta: o el
schema está desactualizado, o el texto visible ganó una pregunta nueva que
el schema no acompañó.

El código de salida es 0 cuando hay paridad total, 1 cuando hay alguna
diferencia y 2 cuando el archivo no se puede leer o no se encuentra ninguna
pregunta en ninguno de los dos lados.

**3. Ajusta el marcador de la sección FAQ** si tu sitio usa un encabezado
distinto de los predeterminados ("perguntas frequentes", "faq" y "dúvidas
frequentes"). Separa los marcadores con comas.

```bash
python faq_schema_parity_check.py pagina.html --marcador-faq "perguntas frequentes,faq,dúvidas comuns"
```

## Preguntas frecuentes

**¿faq-schema-parity-check es realmente gratuito?**
Sí. Es de código abierto con licencia MIT.

**¿La herramienta corrige el schema automáticamente?**
No. Solo señala la diferencia. Decidir si corregir el texto visible o el
schema es una decisión editorial, no mecánica.

**¿Funciona si no tengo una sección llamada "Perguntas frequentes"?**
Sí, siempre que pases el encabezado correcto con `--marcador-faq`. Sin un
marcador reconocido, la herramienta no sabe dónde empieza la sección FAQ
visible.

## Limitaciones

Depende de que la sección FAQ visible esté marcada con un encabezado
reconocible. Lo predeterminado cubre "perguntas frequentes", "faq" y
"dúvidas frequentes"; añade las variantes de tu sitio con `--marcador-faq`.
No valida el contenido de la respuesta, solo la presencia y el texto de la
pregunta.

## Metodología

Es una generalización de una verificación de paridad usada desde 2026 en el
proceso editorial de [lucasferrazseo.com](https://lucasferrazseo.com), donde
un FAQ editado sin actualizar el schema solía ser un error recurrente.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é schema markup (dados estruturados)?](https://lucasferrazseo.com/glossario/schema-markup/) (entrada del glosario de Lucas Ferraz SEO): qué es el schema markup, sus tipos, cómo probarlo y qué cambió con el fin del resultado enriquecido de FAQ.
- [O que colocar no FAQ do site para o cliente chegar ao WhatsApp já decidido](https://lucasferrazseo.com/blog/sites-para-empresas/faq-do-site/) (artículo del blog de Lucas Ferraz SEO): qué preguntas incluir en el FAQ de una empresa de servicios: precio, plazo y región.
- [O que se sabe sobre schema markup e IA em 2026](https://lucasferraz.com/blog/schema-markup-e-citacao-por-ia/) (artículo en lucasferraz.com): lo que Google, Microsoft y las mediciones publicadas dicen sobre los datos estructurados y las respuestas de IA.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check): CLI que valida un @graph JSON-LD: @id duplicado, referencias sueltas, nodos aislados.
- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check): Auditoría del sameAs de Organization y Person en JSON-LD: perfiles caídos, duplicados, verificación en Wikidata.
- [structured-data-json-ld](https://github.com/LucasFerrazSEO/structured-data-json-ld): Plantillas de JSON-LD organizadas por tipo de sitio y de página, cada una con un @graph completo.
- [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br): Plantillas de JSON-LD para negocios y publishers brasileños.
- [heading-structure-lint](https://github.com/LucasFerrazSEO/heading-structure-lint): CLI que revisa la jerarquía de encabezados: H1 único, sin niveles saltados, sin encabezados vacíos.

## Cómo contribuir

Los reportes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/faq-schema-parity-check/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE).
