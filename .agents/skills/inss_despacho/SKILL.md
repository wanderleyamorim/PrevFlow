---
name: INSS Despacho
description: Gera uma resposta em formato de texto puro (sem markdown) prontas para "Copiar e Colar" em sistemas do INSS (SABI, PMF, etc).
---

# 📝 Skill: INSS Despacho

Esta Skill garante que as análises documentais sempre produzam saídas em **TEXTO PURO**, prontas para o funcionário do INSS copiar e colar no sistema.

## Regras Estritas

1. A resposta final deve ser **APENAS TEXTO PURO**.
2. **NÃO utilize** tags Markdown (sem `**`, sem `#`, sem listas `-`).
3. Formate em blocos de parágrafos simples e limpos.
4. **Resumo direto:** Evite saudações iniciais ou finais ("Aqui está...", "Espero ajudar"). Vá direto ao ponto.
5. Em caso de dados sensíveis, use `pii_masker.py` antes de gerar a saída final.
