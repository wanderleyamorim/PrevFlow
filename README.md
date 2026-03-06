# PrevFlow 🛡️ - Inteligência Integrada e Pesquisa Viva

**PrevFlow** é a evolução do assistente local focado na rotina do servidor do INSS. Diferente de soluções estáticas, o PrevFlow opera sob o conceito de **Pesquisa Viva**, conectando as fontes mais recentes do Portal IN com o conhecimento prático do dia a dia via NotebookLM.

⚠️ **DISCLAIMER OFICIAL E RESPONSABILIDADE DOS DADOS** ⚠️

> Esta ferramenta **NÃO** é uma aplicação oficial do Governo Federal ou do INSS. É um projeto auxiliar construído para uso pessoal/estudo de produtividade no serviço público.
>
> **Atenção Servidor:** Ao lidar com dados sensíveis de cidadãos brasileiros (CPFs, NBs, Nomes, Informações Previdenciárias e Bancárias), o servidor público federal está sob o escopo da Lei Geral de Proteção de Dados (LGPD) e normativos internos de segurança da informação do Governo. **O PrevFlow não exime o servidor dessa responsabilidade.** Dados reais de segurados jamais devem ser transmitidos sem o devido mascaramento para servidores externos ou LLMs não-homologados.

## 🚀 O Conceito de Pesquisa Viva

O INSS centraliza as atualizações no **Portal IN**, onde os servidores mantêm as normas sempre atualizadas.

- **Fim dos PDFs Estáticos:** Fazer download de PDFs não é mais recomendado, pois em breve estarão desatualizados. A pesquisa "viva" diretamente na fonte oficial é o único caminho seguro para a fundamentação legal.
- **Busca Integrada:** O PrevFlow utiliza o browser integrado para realizar buscas automáticas. Ao digitar uma dúvida, o sistema varre tudo sobre o tema: Normas, Portarias, Biblioteca, ILP, Guias e ACPs.
- **Compilação e Despacho:** O resultado é compilado pela IA, que fornece automaticamente:
  - **Despacho Compacto:** Pronto para o SIDEPE (Texto Puro).
  - **Fundamentação Detalhada:** Com fontes e artigos na íntegra para um aprofundamento maior e segurança em auditorias.

## 🧠 Sinergia com NotebookLM (Conhecimento Prático)

Enquanto as normas oficiais estão no Portal IN, o conhecimento do "corre" diário reside no **NotebookLM**.

- **Bizus e E-mails:** O PrevFlow acessa via MCP os cadernos alimentados com conteúdos recebidos por e-mails, informativos da Intraprev e modelos de despachos que ainda não foram consolidados em normas, mas que auxiliam na prática imediata. Esta foi a melhor ideia de "segundo cérebro" que utilizei até hoje — superior ao Obsidian, Notion, etc.
- **Extração Inteligente:** A IA cria perguntas, cruza fontes e extrai resultados prontos para o uso a partir de informações que antes ficavam dispersas em caixas de entrada.

## 🛡️ Segurança e Privacidade (Privacy-First)

A essência de segurança do projeto permanece inalterada, seguindo o modelo **Zero Trust**:

1. **Motor Nativo (Antigravity):** Operações web e processamento local sem necessidade de apps de terceiros pesados.
2. **Anonimização (PII Masker):** Antes de qualquer processamento por modelos de nuvem, CPFs, NBs e Nomes são mascarados localmente por Regex. A IA nunca vê dados reais.
3. **Foco Local:** Preferência por processamento local sempre que o hardware permitir (via Ollama).

## 📁 Estrutura do Projeto

- `.agents/skills/` -> Inteligência de negócio e conexão com NotebookLM/Portal IN.
- `.agents/rules/` -> Diretrizes comportamentais e memória de segurança.
- `scripts/` -> Motores de anonimização e automação.

---

_Inspirado nas melhores práticas globais de construção de Agentes IA. Feito de servidor para servidor, focado em agilidade normativa e segurança extrema._
