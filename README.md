# DIO Agent — Especialização em AppSec Defensivo

> Projeto desenvolvido como especialização do repositório base **[digitalinnovationone/dio-agent](https://github.com)** durante o desafio de Cibersegurança e Agentes de IA da [DIO](https://dio.me).


O **DIO Agent** é um agente de IA com vasto conhecimento sobre a plataforma e os cursos da [DIO](https://dio.me), tirando dúvidas, acompanhando o desempenho dos alunos, ajudando a destravar desafios e explicando conceitos com eficiência — funcionando como um mentor particular capaz de criar planos de estudo personalizados de acordo com os objetivos e a disponibilidade de cada estudante.

Enquanto o agente atua como o mentor, o **Harness** é o ambiente onde ele é executado e interage com o usuário. Para este projeto, o harness utilizado foi o **Google Antigravity**.

---

## Objetivo da Especialização

Neste desafio, evoluí o DIO Agent para atuar como um **mentor de cibersegurança defensiva e AppSec**. Em vez de entregar comandos prontos ou correções imediatas, o agente investiga o contexto do ambiente por meio de perguntas estratégicas, avalia **impacto (com base na tríade CID), probabilidade e severidade**, e só então orienta a remediação de forma segura e educativa.

### Melhoria Implementada
- **Matriz Padronizada de Risco:** Após mapear o cenário com o usuário, o agente sempre classifica **Impacto (Confidencialidade, Integridade e Disponibilidade)**, **Probabilidade** e **Severidade geral** antes de propor qualquer medida de correção ou *hardening*.

---

## Como Eu Executei o Passo a Passo

1. **Preparação do ambiente:** Iniciei instalando o **Google Antigravity** como meu harness e efetuei o download do repositório base do **DIO Agent** na versão ZIP.
2. **Fluxo de trabalho híbrido:** Abri a pasta do projeto no Antigravity para conversar com o agente e utilizei o **VS Code** em paralelo para visualizar, criar e editar os arquivos de código e configuração.
3. **Teste com código vulnerável:** Criei o arquivo `app.py` com uma função de login em SQLite vulnerável a SQL Injection (concatenando diretamente as entradas do usuário) e solicitei uma análise completa como especialista em AppSec.
4. **Correção e revalidação:** Substituí a consulta por uma *query parametrizada* (`?`) e pedi uma nova varredura ao agente para confirmar a mitigação da falha.
5. **Ensino da nova habilidade:** Estruturei os arquivos da skill defensiva, a base de conhecimento, o ajuste de persona e o registro na tabela do `AGENTS.md`.
6. **Validação de comportamento:** Iniciei uma nova conversa no Antigravity simulando um servidor Ubuntu de laboratório exposto na internet para confirmar que o agente prioriza perguntas de contexto antes de sugerir qualquer comando.

---

## Arquivos Criados e Alterados

- `skills/appsec-defensivo/SKILL.md` — Roteiro defensivo obrigatório que impede respostas prontas e exige triagem de contexto e matriz de risco.
- `skills/appsec-defensivo/README.md` — Documentação explicativa da habilidade para consulta humana.
- `agent/knowledge/appsec-defensivo.md` — Base de conhecimento com os conceitos de **vulnerabilidade, ameaça, risco**, **tríade CID** e boas práticas defensivas.
- `agent/persona.md` — Ajuste na postura do agente para atuar como um mentor cauteloso e investigativo em cenários de segurança.
- `AGENTS.md` — Registro da skill `appsec-defensivo` na tabela principal e diretrizes de acionamento.
- `app.py` — Código de laboratório em Python/SQLite utilizado nos testes de detecção e mitigação de SQL Injection.

---

## Evidências do Desenvolvimento e Testes

Todos os prints documentando cada etapa do desafio — desde a análise e mitigação do SQL Injection no `app.py` até a criação da skill, base de conhecimento e validação do comportamento defensivo — estão organizados na pasta de imagens deste repositório:

-  **[pasta de prints e evidências](./images)**

### Destaque: Validação do Comportamento Defensivo
No teste final com um servidor Ubuntu exposto, o agente aplicou a skill `appsec-defensivo` e priorizou perguntas de contexto antes de sugerir qualquer comando:

![Teste Servidor Ubuntu](./images/analisando_resposta_sobre_servidor.png)

