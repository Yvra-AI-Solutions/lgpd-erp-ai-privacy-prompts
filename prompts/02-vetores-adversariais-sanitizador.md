# Prompt 02 — Gerador de Casos de Teste Adversariais para Sanitizador Determinístico de Borda

**Quando usar:** Em tempo de desenvolvimento para gerar baterias de testes unitários com dados 100% sintéticos validando extratores e regexes determinísticos antes do deploy.

## System / User Prompt

```markdown
Gere 20 vetores sintéticos adversariais (usando apenas dados fictícios claramente inválidos/reservados) para testar um sanitizador determinístico de texto de ERP em Português-BR.

Cubra variações difíceis de formatação encontradas em campos livres e títulos de janelas:
- CPFs com pontuação parcial, espaços extras ou colados a rótulos (`"Cliente:123.456.789-00(Ativo)"`).
- E-mails, telefones celulares/fixos com DDI/DDD variado e nomes próprios após prefixos (`"A/C"`, `"Resp."`, `"Operador:"`).
- Falsos positivos que NÃO devem ser corrompidos (códigos NCM, CFOP, chaves de produto internas, valores monetários `R$ 1.234,56` e datas).
Retorne JSON: `{ "test_vectors": [{ "id": string, "raw_input": string, "expected_sanitized_output": string, "edge_case_category": string }] }`.
```
