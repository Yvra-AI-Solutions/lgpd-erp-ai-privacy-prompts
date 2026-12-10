# LGPD e Governança na Leitura de Telas de ERP por IA: Redação Determinística & Crypto-Shredding

![Lente de Redação Determinística e Crypto-Shredding sob a LGPD](./assets/hero.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![LGPD Compliance](https://img.shields.io/badge/LGPD-Arts.%206%2C%2011%2C%2012%2C%2039%2C%2046-cd4189.svg)](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)
[![Yvra AI Solutions](https://img.shields.io/badge/Yvra%20AI-yvra--ai.com-6e2049.svg)](https://www.yvra-ai.com)

> **Princípio Arquitetural:** Nunca delegue redação de PII nem detecção de telas sensíveis a prompts em runtime. Use LLMs **em tempo de desenvolvimento e auditoria de CI/CD** (como nos prompts deste repositório) para validar schemas de banco, gerar vetores de teste determinísticos e apoiar homologação humana de catálogo.

## Pipeline Determinístico em 4 Camadas

Hashes simples como `SHA-256(cpf)` não anonimizam dados de baixa entropia ($10^9$ combinações). A arquitetura de privacidade combina bloqueio manual (`is_sensitive_screen = true`), processamento efêmero em RAM, sanitização determinística na borda e trilha segregada `HMAC-SHA256` + *crypto-shredding* no KMS (≤ 180 dias).

![Fluxograma das 4 Camadas Determinísticas de Governança LGPD](./assets/diagram.svg)

## Prompts & Contratos Incluídos

| Arquivo | Objetivo | Saída Estruturada |
| :--- | :--- | :--- |
| [`prompts/01-auditor-estatico-schema-lgpd.md`](./prompts/01-auditor-estatico-schema-lgpd.md) | Bloquear em PRs colunas com PII em claro ou hashes diretos de baixa entropia | [`schemas/privacy-audit.schema.json`](./schemas/privacy-audit.schema.json) |
| [`prompts/02-vetores-adversariais-sanitizador.md`](./prompts/02-vetores-adversariais-sanitizador.md) | Gerar vetores sintéticos PT-BR para testar sanitizadores determinísticos de borda | JSON `test_vectors[]` |
| [`prompts/03-checklist-homologacao-telas-sensiveis.md`](./prompts/03-checklist-homologacao-telas-sensiveis.md) | Apoiar o revisor humano na homologação manual de `is_sensitive_screen = true` | Checklist com `MANDATORY_HUMAN_SIGN_OFF` |

## Ecossistema Complementar (Yvra AI Solutions)

- **Guia Executivo B2B:** [LGPD e governança na leitura de telas de ERP por IA — Blog Yvra AI](https://www.yvra-ai.com/blog/lgpd-governanca-leitura-telas-erp-ia)
- **Série Completa no GitHub (`Yvra-AI-Solutions`):**
  - [`erp-ui-reverse-engineering-prompts`](https://github.com/Yvra-AI-Solutions/erp-ui-reverse-engineering-prompts) — Engenharia reversa não invasiva de fluxos de ERP
  - [`erp-ai-agent-guardrails-prompts`](https://github.com/Yvra-AI-Solutions/erp-ai-agent-guardrails-prompts) — Boas práticas sem expor o banco (OWASP LLM06)
  - [`gemini-ai-finops-routing-prompts`](https://github.com/Yvra-AI-Solutions/gemini-ai-finops-routing-prompts) — Roteamento Multi-Tier & Batch API com Gemini IA
  - [`delphi-vcl-a2ui-webmcp-prompts`](https://github.com/Yvra-AI-Solutions/delphi-vcl-a2ui-webmcp-prompts) — Desktop VCL/Delphi + A2UI v1.0 + W3C WebMCP

## Fontes Jurídicas e Técnicas

1. **LGPD — Lei nº 13.709/2018:** https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
2. **ANPD — Guia Orientativo para Definições dos Agentes de Tratamento:** https://www.gov.br/anpd/pt-br/documentos-e-publicacoes/guia-orientativo-para-definicoes-dos-agentes-de-tratamento-de-dados-pessoais-e-do-encarregado.pdf
3. **WP29 / EDPB — Opinion 05/2014 on Anonymisation Techniques:** https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2014/wp216_en.pdf
4. **NIST SP 800-188 — De-Identifying Government Datasets:** https://csrc.nist.gov/pubs/sp/800/188/final
