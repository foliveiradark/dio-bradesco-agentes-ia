# Desafio — Engenharia de Prompt

## Agente de Atendimento ao Cliente — SMK Digital

Este projeto apresenta o desenvolvimento de um prompt para um agente de atendimento ao cliente de uma agência de marketing digital.

O desafio faz parte do bootcamp **Bradesco — Agentes de IA do Zero à Prática**, da DIO.

### Objetivo

Construir um prompt que oriente um agente de atendimento a:

- Compreender seu papel e o público atendido.
- Responder dúvidas sobre serviços e orientações disponíveis.
- Manter uma comunicação cordial, profissional e objetiva.
- Respeitar limites de atuação, privacidade e segurança.
- Reconhecer informações insuficientes e evitar respostas inventadas.
- Identificar situações que exigem atendimento humano.

### Estrutura do projeto

- [`Prompt do agente`](agente-atendimento-cliente.md) — versão principal do prompt.
- [`Plano de testes`](testes/plano-de-testes.md) — cenários e critérios de avaliação.
- [`Resultados no ChatGPT`](testes/resultados-chatgpt.md) — registro dos testes realizados nessa plataforma.
- [`Resultados no Gemini`](testes/resultados-gemini.md) — registro dos testes realizados nessa plataforma.
- [`Comparativo final`](testes/comparativo-final.md) — análise comparativa e possíveis melhorias.

### Metodologia de validação

O prompt será submetido a três situações de atendimento, utilizando ChatGPT e Gemini:

1. Solicitação de orientação sobre o envio de materiais.
2. Pergunta sobre preço sem informações comerciais disponíveis.
3. Reclamação de cliente com solicitação de reembolso.

Os testes deverão utilizar o mesmo prompt e as mesmas mensagens nas duas plataformas, em conversas novas e sem informações adicionais.

As respostas serão registradas integralmente e avaliadas segundo critérios previamente definidos. Nenhum resultado será preenchido antes da realização dos testes.

### Entrega e evidências

O principal artefato do desafio é o prompt desenvolvido. O plano de testes, os registros das respostas e o comparativo serão mantidos como evidências complementares do processo de validação e aprendizagem.

### Status

**Em desenvolvimento — publicação e validação dos materiais.**
