---
name: INSS NotebookLM (Conhecimento Diário)
description: Pesquisa diretrizes práticas, bizus, e-mails e anotações do dia a dia no NotebookLM do usuário (https://notebooklm.google.com/notebook/a51b20f6-9902-4f20-9ba5-e74ec03fb423).
---

# 🧠 Skill: INSS NotebookLM

## 🎯 Objetivo

Consultar a base de conhecimento pessoal do usuário no **NotebookLM** sobre rotinas diárias, bizus, orientações de e-mails, como fazer subtarefas, e qualquer conhecimento não-estruturado que não esteja em normativas oficiais.

## 🛠️ Quando Usar

Sempre que o usuário:

- Fizer **perguntas informais** sobre procedimentos internos ("Como fazer Libdup?").
- Solicitar a **criação de materiais de estudo** (quizzes, flashcards, guias).
- Pedir para **resumir reuniões ou e-mails** salvos no NotebookLM.
- Desejar **gerar um áudio/podcast** sobre um tema específico.
- Precisar de uma **pesquisa profunda na web** para alimentar o conhecimento do caderno.

## ⚙️ Fluxos de Trabalho (MCP notebooklm-mcp)

O ID do caderno central é: `c489f305-d065-465d-a23a-fd4454bfcb4f`.

### 1. Consultar e Conversar (`notebook_query`)

Use para perguntas diretas. O parâmetro `goal` em `chat_configure` pode ajustar o tom (ex: `learning_guide`).

### 2. Gestão Unificada de Fontes (`source_add`)

Não use ferramentas individuais. Use sempre `source_add` para:

- **URLs/YouTube**: `source_type="url"`
- **Arquivos Locais**: `source_type="file"` (PDF, Áudio, Texto)
- **Google Drive**: `source_type="drive"`
- **Texto Colado**: `source_type="text"`

### 3. Criação de Artefatos (Studio)

Para gerar conteúdos ricos, use `studio_create`:

- **Podcast de Revisão**: `artifact_type="audio"` (use `audio_format="deep_dive"`)
- **Guia de Estudo/Briefing**: `artifact_type="report"`
- **Quizzes e Flashcards**: `artifact_type="quiz"` ou `artifact_type="flashcards"`
- **TABELA DE DADOS**: `artifact_type="data_table"` (ótimo para organizar fluxos)

> [!TIP]
> **Sempre monitore o status**: Após `studio_create`, use `studio_status` periodicamente para saber quando o link de download (`download_artifact`) estará disponível.

### 4. Pesquisa Profunda (`research_start`)

Se o caderno não souber a resposta, você pode pesquisar na web e importar os resultados:

1. `research_start(query="assunto", mode="deep")`
2. `research_status` (aguarde o status "completed")
3. `research_import` para salvar no caderno.

### 5. Notas Rápidas (`note`)

Use a ferramenta `note` com `action="create"` para salvar "insights" ou "bizus" rápidos sem precisar de um documento formal.

## ⚠️ Regras Importantes

- **NÃO DEVE** salvar novas notas em arquivos `.md` locais no diretório de trabalho. O "caderno de notas" oficial agora é apenas o NotebookLM.
- Para orientações normativas publicadas, continue usando a skill `inss_pesquisa`. A skill `inss_notebooklm` é restrita a fluxos de trabalho e dicas informais.
