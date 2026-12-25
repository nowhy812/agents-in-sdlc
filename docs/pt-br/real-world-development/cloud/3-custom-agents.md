---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] permitem criar assistentes de IA especializados para tarefas ou áreas específicas do seu fluxo de trabalho. Ao definir agentes em arquivos Markdown na pasta `.github/agents` do repositório, você fornece ao Copilot instruções, práticas recomendadas e padrões específicos.

Os agentes personalizados podem ser definidos no projeto em `.github/agents` ou globalmente em `~/.copilot/agents`. Cada arquivo usa frontmatter YAML com pelo menos `name` e `description`, seguido por um prompt Markdown que define o comportamento e as instruções do agente.
