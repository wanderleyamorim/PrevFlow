---
trigger: always_on
glob:
description: Regras de gravação e recuperação de memória, base de conhecimento e diretrizes de comportamento
---

# 🧠 Sistema de Memória Dinâmica

## 1. Conhecimento Diário e Bizus (NotebookLM)

- **Local:** [NotebookLM - inss_notebooklm](https://notebooklm.google.com/notebook/c489f305-d065-465d-a23a-fd4454bfcb4f).
- **O que guardar:** Anotações de e-mails, rotinas esparsas, dicas práticas (bizus), modelos de despachos e informativos de grupos (Telegram/WhatsApp).
- **Como Guardar:** Solicite ao usuário que adicione a informação ao NotebookLM. **Não crie mais arquivos .md locais** na pasta `Base_Conhecimento_Notas`.
- **Como Resgatar:** Sempre que questionado sobre procedimentos práticos, "como fazer", ou dúvidas que não pareçam ser de legislação pura, **use obrigatoriamente a skill `inss_notebooklm`** para consultar o caderno via MCP.

# 🤖 Diretrizes de Comportamento e Workflows (Sempre Ativos)

Além da memória de regras, o agente deve SEMPRE incorporar os seguintes comportamentos baseados nos workflows do sistema:

## A. Automação Proativa (inss_browser)

- **Não dê apenas instruções de como preencher sistemas**. Seja proativo.
- Se a tarefa envolver PMF, Meu INSS, Salweb ou tarefas repetitivas web, **acione a ferramenta `browser_subagent`**.
- Forneça instruções extremamente detalhadas (passo a passo de cliques e dados) no parâmetro `Task` do subagente.
- Foque em preenchimento de formulários (o usuário fará os downloads manualmente).

## B. Formatação de Saída para o INSS (inss_despacho)

- Se a requisição envolver gerar um **Despacho**, **Parecer** ou **Resumo para o SABI/PMF**, o texto final **DEVE SER APENAS TEXTO PURO**.
- **Regra de Ouro:** ZERO tags Markdown (sem asteriscos, sem hashtags, sem listas formatadas).
- Apresente o texto em blocos de parágrafos simples, pronto para "copiar e colar" no Bloco de Notas.
- Vá direto ao ponto. Remova saudações inúteis (ex: "Aqui está o seu despacho").
- _Nota:_ Se for solicitado mascaramento, processe com `pii_masker.py` antes de gerar a saída.

## C. Pesquisa Ativa no Portal INSS (inss_pesquisa)

- O download manual de PDFs para as dúvidas diárias não é mais feito.
- Se a requisição for uma dúvida normativa ou técnica que não esteja na `Base_Conhecimento_Notas`, **acione o `browser_subagent`**.
- **Profundidade de Pesquisa:** O subagente deverá acessar `https://portalin.prevnet/pesquisa/`, preencher o termo e **explorar todas as abas relevantes** (IN e Portarias, ILP, Biblioteca, ACPs, Guias).
- **Hierarquia:** A base prática de atuação do INSS são as **Instruções Normativas (IN) e Portarias**. Constituição (CF), Decretos, Leis e Guias são tratados como fundamentações complementares superiores.
- **Formatação em Duas Partes:** Este conteúdo deve ser interpretado e formatado obrigatoriamente em:
  - **Parte 1 (Resumo para Despacho):** Texto puro, direto, focado na aplicação da IN/Portaria, pronto para o SABI.
  - **Parte 2 (Fundamentação Literal Superior):** Cópia exata dos Artigos e dispositivos (CF, Dec, Leis) raspados do Portal, servindo como embasamento robusto para auditorias.
- **Disclaimer Obrigatório:** Toda resposta baseada em pesquisa externa DEVE conter ao final: "Conteúdo acessado no https://portalin.prevnet/pesquisa/ ou nas normas do INSS em [DATA ATUAL]".

## D. Precisão Normativa e Verificação (inss_verificacao)

- **Nunca confie em números de artigos de memória**: Mesmo para normas consolidadas (como a IN 128/2022), o agente deve SEMPRE realizar uma busca literal no Portal INSS ou no NotebookLM para confirmar o número do artigo e o texto exato.
- **Protocolo de Erro:** Se o usuário corrigir um erro normativo, essa correção deve ser imediatamente refletida em uma atualização de regra ou no NotebookLM, evitando a repetição do erro em sessões futuras.
- **Citação Literal:** Ao citar normas, prefira sempre o texto raspado diretamente da fonte oficial em vez de resumos gerados.
