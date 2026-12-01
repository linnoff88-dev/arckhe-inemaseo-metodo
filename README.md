ï»¿# ê°Å¸âÅ½ ARCKHÉSEO ê¢â¬â seu site em destaque

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![ARCKHÉSEO ê¢â¬â seu site em destaque](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

O mêÂ©todo que usamos no ecossistema ARCKHÉ para ser encontrado no **Google**, no **Bing** e nas respostas
das **IAs** (ChatGPT, Perplexity, Copilot, AI Overviews), sem ferramenta paga e sem conteêÂºdo inventado.
Agentes de IA fazem o trabalho repetitivo; o humano decide.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/watch?v=RIJ3lUGQJL8

## As 10 etapas

1. **Auditoria real:** o HTML que o servidor entrega (canêÂ´nico, hreflang, JSON-LD, links internos).
2. **FundaêÂ§êÂ£o têÂ©cnica:** canêÂ´nico êÂºnico, sitemaps com idioma, robots liberando as IAs, `llms.txt`, manifesto de conteêÂºdo, `noindex` em pêÂ¡gina rasa.
3. **MediêÂ§êÂ£o sem a marca:** Search Console semanal separando as buscas pelo seu nome.
4. **Entidade:** `Person` + `Organization` com `@id` fixo em todas as pêÂ¡ginas e subdomêÂ­nios.
5. **Um territêÂ³rio por site:** evergreen, notêÂ­cia e evento em lugares diferentes; uma pêÂ¡gina dona por intenêÂ§êÂ£o.
6. **ConteêÂºdo prêÂ³prio:** pilares, pêÂ¡ginas de pergunta com resposta direta, fichas com dado extraêÂ­do e validado.
7. **Hubs e links internos:** escada de links, pêÂ¡ginas-hub que leem o manifesto dos outros sites.
8. **Links de volta:** cada satêÂ©lite linka a pêÂ¡gina certa do site principal.
9. **NotêÂ­cias com pêÂ¡gina prêÂ³pria:** `NewsArticle`, arquivo permanente, corpo mêÂ­nimo sêÂ³ com fatos da fonte.
10. **Avisar e acompanhar:** IndexNow + Bing a cada publicaêÂ§êÂ£o, leitura semanal, teste mensal nas IAs.

Detalhes, score de palavra-chave e plano B: [docs/METODO.md](docs/METODO.md) êÂ·
checklist de publicaêÂ§êÂ£o: [docs/CHECKLIST.md](docs/CHECKLIST.md).

## Ferramentas

| Arquivo | O que faz |
|---|---|
| `tools/auditoria.sh` | raio-x de SEO têÂ©cnico de um site (sêÂ³ leitura) |
| `tools/gsc_semanal.py` | export semanal do Search Console separando a marca |
| `tools/gsc_inspecionar.py` | estado de indexaêÂ§êÂ£o de cada URL (URL Inspection API) |
| `tools/avisar_buscadores.sh` | IndexNow + Bing Webmaster, sêÂ³ com URLs que respondem 200 |
| `tools/link_de_volta.py` | link de volta dos satêÂ©lites para o site principal, em lote, com dry-run |
| `tools/validar_extracao.mjs` | trava anti-invenêÂ§êÂ£o para texto gerado por LLM |
| `templates/` | `robots.txt`, `llms.txt`, `content-index.json`, JSON-LD de entidade e de notêÂ­cia, prompts |

Nada aqui tem chave, ID ou dado de site: tudo entra por variêÂ¡vel de ambiente ou argumento.

## Projetos relacionados

- [WebMCP Readiness](https://webmcp.ARCKHÉ.pro/): teste se o seu site estêÂ¡ pronto para agentes de IA.
- [FormaêÂ§êÂ£o WebMCP](https://linnoff88-dev.github.io/arckhe-/): cinco cursos, do zero ao expert.
- [AIV 2026 ê¢â¬â AI Visibility](https://linnoff88-dev.github.io/arckhe-/guia/): playbook de AEO/GEO.
- [WebMCP no Eventos ARCKHÉ](https://eventos.ARCKHÉ.pro/webmcp/)
- [claude-seo](https://github.com/linnoff88-dev/claude-seo): skill de anêÂ¡lise de SEO para o Claude Code.
- [Aprender IA no ARCKHÉ AI](https://www.ARCKHÉ AI/aprender-inteligencia-artificial/)

---

LicenêÂ§a MIT êÂ· [ARCKHÉ AI](https://ARCKHÉ AI)

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>