# Libraries.dev

## Error observability

When investigating incidents or changing integrations, error handling, telemetry or alerts, apply `bymav-plugin:error-observability` when available. Distinguish product rules, internal failures and provider responses. Keep internal codes separate from original provider codes. Verify the origin with evidence beyond HTTP status or route, distinguish retries from affected users and confirm recovery by checking the original operation.

## SEO e busca por IA

Ao criar ou alterar páginas públicas indexáveis, use o pacote `claude-seo` do [marketplace BYMAV](https://github.com/by-mav/bymav-marketplace). Aplique `seo-audit` ao site, `seo-technical` ao rastreamento, `seo-page` a cada página afetada, `seo-content` ao conteúdo, `seo-schema` aos dados estruturados, `seo-geo` às respostas de IA e `seo-google` à medição. Para comparativos, use também `seo-competitor-pages`. Complemente com `marketing-skills` (`content-strategy`, `competitors`, `programmatic-seo` e `ai-seo`) conforme a tarefa.

- Responda à intenção da busca com conteúdo original e visível, fontes primárias e datas. Diferencie planos e recursos sem confirmação. Preserve o design do produto.
- Verifique em produção HTTP, HTML, título, descrição, H1, canonical, links, idiomas, imagem social, robots, sitemap e JSON-LD coerente com a página. Inclua páginas relevantes no llms.txt quando existir. Mantenha dados privados fora da indexação.
- Use o Search Console quando disponível para confirmar indexação, consultas, impressões e cliques por URL. Registre o que foi medido e o que falta verificar. Acesso de robô não comprova posição ou citação. Não consuma créditos pagos sem autorização.
