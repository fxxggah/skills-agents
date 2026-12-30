# 🧰 Agent Skills

Coleção de **Agent Skills** para ajudar agentes de IA nas principais etapas do desenvolvimento de software: planejamento, especificação, arquitetura, implementação, testes, revisão, segurança e documentação.

A proposta é oferecer um conjunto de ferramentas reutilizáveis para trabalhar com mais organização, qualidade e consistência em projetos de software.

---

## 🗂️ Skills disponíveis

### 🧠 Planejamento e especificação

| Skill | O que faz |
|---|---|
| **[Grill Me](./grill-me/)** | Ajuda a explorar e refinar uma ideia por meio de perguntas. Identifica dúvidas, premissas e decisões que precisam ser esclarecidas antes de começar. |
| **[Grilling](./grilling/)** | Conduz uma entrevista estruturada, aprofundando os pontos importantes e organizando as decisões até chegar a um entendimento claro do problema. É utilizada como suporte ao fluxo do Grill Me. |
| **[TLC Spec-Driven](./tlc-spec-driven/)** | Orienta o desenvolvimento baseado em especificações, organizando requisitos, design, tarefas e implementação em etapas menores e verificáveis. |

### ⚙️ Desenvolvimento e qualidade de código

| Skill | O que faz |
|---|---|
| **[TDD](./tdd/)** | Aplica o desenvolvimento orientado a testes, seguindo o ciclo **Red → Green → Refactor**: criar um teste que falha, implementar a solução e refatorar com segurança. |
| **[Diagnosing Bugs](./diagnosing-bugs/)** | Ajuda a investigar erros e regressões de forma sistemática, buscando reproduzir o problema e encontrar sua causa raiz antes de corrigir. |
| **[Codebase Design](./codebase-design/)** | Apoia a organização e evolução da estrutura do projeto, buscando módulos coesos, interfaces simples e código mais fácil de manter. |
| **[Code Review and Quality](./code-review-and-quality/)** | Revisa alterações para identificar problemas de implementação, legibilidade, arquitetura, segurança e desempenho antes da integração. |

### 🎨 Frontend e testes de interface

| Skill | O que faz |
|---|---|
| **[Impeccable](./impeccable/)** | Ajuda a criar e aprimorar interfaces, trabalhando aspectos como layout, hierarquia visual, tipografia, cores, responsividade e acessibilidade. |
| **[Browser Testing with DevTools](./browser-testing-with-devtools/)** | Permite testar uma aplicação em um navegador real e investigar a interface, o console, as requisições de rede e possíveis problemas de funcionamento. Requer o Chrome DevTools MCP configurado. |

### 🔐 Segurança e documentação

| Skill | O que faz |
|---|---|
| **[Security Audit](./security-audit/)** | Analisa o projeto em busca de vulnerabilidades e riscos de segurança, apresentando problemas encontrados e recomendações de correção. |
| **[ADR Setup](./adr-setup/)** | Configura registros de decisões arquiteturais (*Architecture Decision Records*), permitindo documentar decisões importantes, seus motivos e consequências. |
| **[Archify](./archify/)** | Ajuda a analisar e documentar a arquitetura do projeto por meio de diagramas que representam componentes, fluxos, dados e relacionamentos. |
| **[Archify PR](./archify-pr/)** | Complementa o Archify, analisando mudanças entre branches ou Pull Requests e gerando diagramas para facilitar o entendimento das alterações. Depende do Archify principal. |

---

## 🔄 Fluxo de trabalho sugerido

As Skills podem ser combinadas ao longo do desenvolvimento. Para uma funcionalidade de maior porte, um fluxo possível é:

1. **💡 Entender a ideia:** use `Grill Me` e `Grilling` para esclarecer objetivos, requisitos e dúvidas.
2. **📝 Criar a especificação:** use `TLC Spec-Driven` para organizar requisitos, critérios de aceitação e tarefas.
3. **🏗️ Planejar a arquitetura:** use `Codebase Design` para pensar na estrutura e `ADR Setup` para registrar decisões importantes.
4. **💻 Implementar:** use `TDD` para desenvolver com testes e evoluir a solução em pequenas etapas.
5. **🐛 Investigar problemas:** use `Diagnosing Bugs` quando encontrar erros ou regressões.
6. **🔎 Revisar o código:** use `Code Review and Quality` para avaliar a implementação.
7. **🖥️ Validar a interface:** use `Impeccable` e `Browser Testing with DevTools` quando a tarefa envolver frontend.
8. **🛡️ Verificar a segurança:** use `Security Audit` antes de publicar ou quando houver mudanças sensíveis.
9. **📊 Documentar:** use `Archify` e `Archify PR` quando diagramas ajudarem a explicar a arquitetura ou as alterações.

> **Importante:** nem toda tarefa precisa passar por todas as etapas. Escolha as Skills conforme o tamanho, o risco e o tipo de mudança. Uma correção pequena, por exemplo, pode exigir apenas diagnóstico, testes e revisão.

---

## 📌 Observações

- Algumas Skills dependem de ferramentas externas ou configurações específicas do ambiente. Consulte as instruções de cada diretório antes de utilizá-las.
- `Grill Me` e `Grilling` fazem parte do mesmo fluxo de refinamento de ideias.
- `Archify PR` é complementar e depende da Skill principal `Archify`.
- As Skills orientam o agente, mas não substituem a validação do resultado. Revise as alterações e execute os testes adequados ao projeto.

---

<p align="center">
  Feito para apoiar um desenvolvimento de software mais organizado, consistente e confiável. 🚀
</p>
