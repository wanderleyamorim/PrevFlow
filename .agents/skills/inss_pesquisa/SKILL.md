---
name: INSS Pesquisa Normativa
description: Pesquisa orientações recentes e normativas no Portal INSS via Intranet.
---

# 🔍 Skill: INSS Pesquisa Normativa

Esta Skill permite que o assistente busque normativas atualizadas diretamente na Intranet do INSS, explorando múltiplas fontes para máxima precisão técnica e fundamentação robusta.

## Instruções de Uso para o Agente

1. Para dúvidas normativas não constantes no caderno de notas, acione o `browser_subagent`.
2. O `Task` deve instruir a pesquisa profunda e a cópia literal:
   - "Acesse `https://portalin.prevnet/pesquisa/`."
   - "Insira o termo de busca."
   - "Analise os resultados na aba 'IN e Portarias'."
   - "Navegue também pelas abas **ILP**, **Biblioteca** e **ACPs** se o tema exigir maior detalhamento."
   - **IMPORTANTE:** "Extraia a explicação e COPIE O TEXTO LITERAL (Artigos, Parágrafos) das normativas que embasam a resposta."
3. Analise a informação raspada e formule a resposta OBRIGATORIAMENTE em duas partes:
   - **Parte 1 (Resumo para Despacho):** Texto puro, direto, focado na aplicação prática da IN/Portaria, sem saudações (estilo `inss_despacho`).
   - **Parte 2 (Fundamentação Literal Superior):** A cópia exata dos Artigos e dispositivos (CF, Decretos, Leis) raspados do Portal, entre aspas, servindo como embasamento robusto para auditorias.
4. **Resumo fundamentado:** Sempre inclua ao final de tudo o disclaimer:
   - _"Conteúdo acessado no https://portalin.prevnet/pesquisa/ ou nas normas do INSS disponíveis para consulta em [DATA ATUAL]."_
5. **Nota:** Requer conexão com a Intranet do INSS (VPN ou rede local).
