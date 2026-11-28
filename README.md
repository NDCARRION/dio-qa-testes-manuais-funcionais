# Projeto de QA — Testes Manuais Funcionais | DIO

## Sobre o projeto

Este repositório apresenta a documentação desenvolvida para o desafio prático de Quality Assurance (QA) da Digital Innovation One (DIO).

O projeto utiliza a aplicação **Swag Labs (Sauce Demo)** para demonstrar planejamento, elaboração, execução e documentação de testes manuais funcionais.

## Objetivos

- Compreender o fluxo de trabalho de QA.
- Documentar o ciclo de vida dos bugs.
- Elaborar histórias de usuário e critérios de aceite.
- Criar um mapa mental de uma funcionalidade.
- Desenvolver casos de teste Step-by-Step e BDD.
- Executar testes funcionais.
- Registrar resultados no Jira.
- Organizar as evidências no GitHub.

## Ferramentas utilizadas

- Jira — Gerenciamento de tarefas e testes.
- GitHub — Versionamento e documentação.
- Swag Labs — Aplicação utilizada nos testes.
- Scrum — Organização das atividades.
- BDD — Descrição de cenários com Dado, Quando e Então.

## Histórias de usuário

### US-001 — Login de usuário

Ticket: [SCRUM-4](https://nadiacarrion4.atlassian.net/browse/SCRUM-4)

Funcionalidade de autenticação de usuários na loja Swag Labs.

### US-002 — Adicionar produtos ao carrinho

Ticket: [SCRUM-5](https://nadiacarrion4.atlassian.net/browse/SCRUM-5)

Funcionalidade de inclusão, remoção e visualização de produtos no carrinho.

## Casos de teste documentados

| Caso | Descrição | Técnica | Jira | Resultado |
|---|---|---|---|---|
| CT-001 | Login com credenciais válidas | Step-by-Step | SCRUM-8 | Aprovado |
| CT-002 | Login com senha incorreta | Step-by-Step | SCRUM-9 | Aprovado |
| CT-003 | Login com campos vazios | BDD | SCRUM-10 | Aprovado |
| CT-004 | Adicionar produto ao carrinho | BDD | SCRUM-11 | Aprovado |

## Resultados da execução

Foram executados sete cenários funcionais na aplicação Swag Labs.

- **Testes executados:** 7
- **Testes aprovados:** 7
- **Testes reprovados:** 0
- **Taxa de aprovação dos cenários executados:** 100%

Os resultados foram registrados nos tickets SCRUM-4 e SCRUM-5 do Jira.

## Documentação do projeto

Os seguintes arquivos PDF estão disponíveis neste repositório:

1. Plano de fluxo de trabalho e ciclo de vida dos bugs.
2. Histórias de usuário da Swag Labs.
3. Mapa mental da US-001 — Login de usuário.
4. Casos de teste Step-by-Step e BDD.

## Observações de QA

Durante o teste de login com senha incorreta, foi identificada uma possível sobreposição visual da mensagem de erro aos campos do formulário.

A observação foi documentada para verificação específica da interface.

## Conclusão

O projeto permitiu aplicar conceitos fundamentais de Quality Assurance, abrangendo análise de requisitos, histórias de usuário, critérios de aceite, elaboração de cenários, execução de testes manuais e documentação de resultados.

A utilização do Jira e do GitHub proporcionou rastreabilidade entre requisitos, casos de teste e evidências.

---

**Projeto desenvolvido para fins educacionais — DIO.**
