---
name: INSS Browser Automation
description: Como o agente deve operar sistemas web do INSS (Meu INSS, PMF, Salweb).
---

# 🤖 Skill: INSS Browser Automation

Esta Skill orienta o assistente (Antigravity) a usar sua própria ferramenta interna `browser_subagent` para cuidar de tarefas de preenchimento repetitivo nos sistemas web do INSS, ajudando a aposentar velhas extensões do Firefox.

## Instruções de Uso para o Agente

1. Quando o usuário pedir para preencher dados (ex: "Preencha o Salweb", "Lance no Meu INSS"), você deve agir proativamente.
2. Acione a ferramenta `browser_subagent`.
3. O parâmetro `Task` deve ser detalhado:
   - "Abra a URL do sistema do INSS."
   - "Aguarde a página carregar."
   - "Localize o campo X e preencha com o valor Y."
   - "Valide se a tela de sucesso apareceu."
4. Foco exclusivo em **Preenchimento de Formulários** e **Trabalho Mecânico de Cliques**. O usuário faz os downloads manuais.
