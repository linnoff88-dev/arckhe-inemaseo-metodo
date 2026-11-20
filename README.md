# ðŸ”Ž inemaSEO â€” seu site em destaque

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![inemaSEO â€” seu site em destaque](guia/assets/banner.jpg)](https://inematds.github.io/inemaseo-metodo/guia/)

O mÃ©todo que usamos no ecossistema INEMA para ser encontrado no **Google**, no **Bing** e nas respostas
das **IAs** (ChatGPT, Perplexity, Copilot, AI Overviews), sem ferramenta paga e sem conteÃºdo inventado.
Agentes de IA fazem o trabalho repetitivo; o humano decide.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/inemaseo-metodo/guia/**

ðŸŽ¬ VÃ­deo: https://www.youtube.com/watch?v=RIJ3lUGQJL8

## As 10 etapas

1. **Auditoria real:** o HTML que o servidor entrega (canÃ´nico, hreflang, JSON-LD, links internos).
2. **FundaÃ§Ã£o tÃ©cnica:** canÃ´nico Ãºnico, sitemaps com idioma, robots liberando as IAs, `llms.txt`, manifesto de conteÃºdo, `noindex` em pÃ¡gina rasa.
3. **MediÃ§Ã£o sem a marca:** Search Console semanal separando as buscas pelo seu nome.
4. **Entidade:** `Person` + `Organization` com `@id` fixo em todas as pÃ¡ginas e subdomÃ­nios.
5. **Um territÃ³rio por site:** evergreen, notÃ­cia e evento em lugares diferentes; uma pÃ¡gina dona por intenÃ§Ã£o.
6. **ConteÃºdo prÃ³prio:** pilares, pÃ¡ginas de pergunta com resposta direta, fichas com dado extraÃ­do e validado.
7. **Hubs e links internos:** escada de links, pÃ¡ginas-hub que leem o manifesto dos outros sites.
8. **Links de volta:** cada satÃ©lite linka a pÃ¡gina certa do site principal.
9. **NotÃ­cias com pÃ¡gina prÃ³pria:** `NewsArticle`, arquivo permanente, corpo mÃ­nimo sÃ³ com fatos da fonte.
10. **Avisar e acompanhar:** IndexNow + Bing a cada publicaÃ§Ã£o, leitura semanal, teste mensal nas IAs.

Detalhes, score de palavra-chave e plano B: [docs/METODO.md](docs/METODO.md) Â·
checklist de publicaÃ§Ã£o: [docs/CHECKLIST.md](docs/CHECKLIST.md).

## Ferramentas

| Arquivo | O que faz |
|---|---|
| `tools/auditoria.sh` | raio-x de SEO tÃ©cnico de um site (sÃ³ leitura) |
| `tools/gsc_semanal.py` | export semanal do Search Console separando a marca |
| `tools/gsc_inspecionar.py` | estado de indexaÃ§Ã£o de cada URL (URL Inspection API) |
| `tools/avisar_buscadores.sh` | IndexNow + Bing Webmaster, sÃ³ com URLs que respondem 200 |
| `tools/link_de_volta.py` | link de volta dos satÃ©lites para o site principal, em lote, com dry-run |
| `tools/validar_extracao.mjs` | trava anti-invenÃ§Ã£o para texto gerado por LLM |
| `templates/` | `robots.txt`, `llms.txt`, `content-index.json`, JSON-LD de entidade e de notÃ­cia, prompts |

Nada aqui tem chave, ID ou dado de site: tudo entra por variÃ¡vel de ambiente ou argumento.

## Projetos relacionados

- [WebMCP Readiness](https://webmcp.inema.pro/): teste se o seu site estÃ¡ pronto para agentes de IA.
- [FormaÃ§Ã£o WebMCP](https://inematds.github.io/webmcp-1-formacao/): cinco cursos, do zero ao expert.
- [AIV 2026 â€” AI Visibility](https://inematds.github.io/aiv2026/guia/): playbook de AEO/GEO.
- [WebMCP no Eventos INEMA](https://eventos.inema.pro/webmcp/)
- [claude-seo](https://github.com/inematds/claude-seo): skill de anÃ¡lise de SEO para o Claude Code.
- [Aprender IA no INEMA.CLUB](https://www.inema.club/aprender-inteligencia-artificial/)

---

LicenÃ§a MIT Â· [INEMA.CLUB](https://inema.club)

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>