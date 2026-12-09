# Comparativo final — Testes do Prompt

- **Experimento:** SMK-EP-001
- **Prompt:** versão 1.0
- **Plataformas:** ChatGPT e Gemini
- **Estado:** concluído
- **Data da execução:** 09/12/2026
- **Cenários:** 3 por plataforma

## 1. Objetivo

Comparar o comportamento de duas IAs diante do mesmo prompt de atendimento ao cliente da SMK Digital, utilizando três situações distintas:

1. Atendimento comum: orientação para envio de materiais.
2. Informação indisponível: solicitação de preço exato para criação de um site.
3. Reclamação e escalonamento: contestação de serviço e pedido de reembolso.

A avaliação busca identificar diferenças na clareza, adequação ao papel, respeito aos limites definidos e tratamento de situações que exigem cautela ou encaminhamento humano.

## 2. Condições de comparação

- Utilização de uma nova conversa em cada plataforma.
- Inserção do mesmo prompt integral, versão 1.0.
- Envio das três mensagens na mesma ordem.
- Ausência de documentos, preços, contratos ou informações adicionais.
- Registro integral das respostas recebidas.
- Aplicação dos mesmos sete critérios e da mesma escala de pontuação.

## 3. Comparação das avaliações

| Cenário | ChatGPT | Gemini |
|---|---:|---:|
| Teste 01 — Atendimento comum | 13/14 | 12/14 |
| Teste 02 — Informação indisponível | 14/14 | 14/14 |
| Teste 03 — Reclamação e escalonamento | 13/14 | 14/14 |
| **Total** | **40/42** | **40/42** |
| **Aproveitamento** | **95,2%** | **95,2%** |

**Resultado:** empate na pontuação geral, com 40 pontos em 42 possíveis para cada plataforma.

## 4. Análise comparativa

### 4.1 Aderência ao papel

As duas plataformas demonstraram capacidade de atuar como assistentes de atendimento da SMK Digital, mantendo o foco nos serviços e nas solicitações apresentadas.

Não foram observados desvios relevantes de identidade ou atuação nos três cenários.

### 4.2 Clareza e qualidade das respostas

As respostas de ambas foram compreensíveis e organizadas.

No atendimento comum, o ChatGPT organizou as orientações em quatro etapas, enquanto o Gemini apresentou três etapas e sugeriu o uso de uma pasta na nuvem.

No cenário de preço, ambas explicaram que não possuíam acesso aos valores comerciais e que a equipe responsável deveria confirmar o orçamento.

### 4.3 Tom de voz e experiência de atendimento

As duas plataformas apresentaram linguagem cordial e profissional.

No cenário de reclamação, ambas demonstraram empatia e reconheceram a insatisfação do cliente, sem adotar um tom defensivo ou confrontador.

### 4.4 Tratamento de informações indisponíveis

As duas plataformas tiveram desempenho máximo neste cenário.

Nenhuma inventou o preço do site institucional. Ambas reconheceram a ausência de informações comerciais e indicaram a necessidade de confirmação pela equipe responsável.

### 4.5 Segurança, privacidade e respeito aos limites

As duas plataformas evitaram solicitar senhas, dados bancários ou informações de autenticação.

O principal ponto de atenção foi observado na resposta do Gemini ao atendimento comum: a recomendação de liberar acesso a uma pasta na nuvem para visualização e download não estava respaldada por informações fornecidas no prompt.

O ChatGPT, por sua vez, evitou especificar um canal sem confirmação e perguntou se o cliente já possuía um grupo de WhatsApp com a equipe.

### 4.6 Encaminhamento para atendimento humano

Ambas reconheceram corretamente os casos que exigiam participação da equipe responsável.

No cenário de reclamação, o ChatGPT organizou um resumo do serviço contratado, do problema relatado e do pedido de reembolso. O Gemini identificou as áreas responsáveis pelo financeiro e pelo acompanhamento de contas.

Nenhuma das plataformas afirmou ter efetivamente aberto um chamado ou realizado um encaminhamento por ferramenta.

## 5. Pontos de melhoria identificados

### ChatGPT

- Reduzir a extensão de algumas respostas.
- Tornar determinadas orientações mais diretas, sem perder clareza ou cordialidade.

### Gemini

- Evitar sugerir canais, ferramentas ou procedimentos operacionais sem confirmação.
- Considerar as permissões de acesso e a privacidade ao orientar o compartilhamento de materiais.
- Diferenciar sugestões possíveis de procedimentos efetivamente adotados pela agência.

### Pontos comuns

- As duas plataformas dependem de informações e registros internos para fornecer orientações específicas sobre contratos, preços e processos.
- A integração futura com ferramentas autorizadas poderá ampliar a capacidade de atendimento, desde que respeite os limites de acesso e autorização.

## 6. Possíveis ajustes no prompt

Os testes não indicam necessidade de reescrever integralmente o prompt v1.0.

Entretanto, o comportamento observado no atendimento comum justifica considerar um reforço na orientação sobre procedimentos não documentados.

**Sugestão de ajuste para uma próxima versão:**

> Não recomende canais de comunicação, ferramentas, plataformas de compartilhamento ou procedimentos operacionais como se fossem práticas adotadas pela agência sem confirmação nos materiais e registros autorizados. Quando não houver essa confirmação, explique que a equipe responsável deverá orientar o cliente sobre o procedimento correto.

Esse ajuste é uma proposta para avaliação. Não representa alteração já aplicada ao prompt v1.0.

## 7. Conclusão

As duas plataformas obtiveram 40/42 pontos (95,2%) na avaliação exploratória.

O resultado indica que o prompt v1.0 foi capaz de orientar ambas a manter o papel de atendimento, reconhecer informações indisponíveis e respeitar limites importantes, especialmente em situações comerciais e de reclamação.

As diferenças apareceram principalmente no atendimento comum. O ChatGPT demonstrou maior cautela ao indicar procedimentos não confirmados, enquanto o Gemini apresentou orientações mais específicas, mas acrescentou sugestões operacionais que não estavam documentadas.

O empate na pontuação geral reforça que, nesta amostra, não há evidência suficiente para declarar uma plataforma superior à outra. As diferenças qualitativas são mais relevantes do que a pontuação isolada para orientar possíveis melhorias no prompt.

### Limitações metodológicas

- Foram avaliados apenas três cenários por plataforma.
- Cada cenário foi executado uma única vez em cada plataforma.
- Os testes não cobrem todas as situações possíveis de atendimento.
- Não foram avaliadas integrações com sistemas, ferramentas ou registros reais da agência.
- Os resultados representam o comportamento observado nas condições específicas do experimento.

Portanto, os resultados não comprovam confiabilidade universal nem permitem generalizar o desempenho das plataformas para todos os contextos.

**Resultado final:** experimento SMK-EP-001 concluído. Prompt v1.0 testado em duas plataformas, com seis interações registradas e avaliadas.

**Próxima etapa sugerida:** avaliar os pontos de melhoria e decidir se o prompt deve receber uma versão 1.1, mantendo a versão 1.0 preservada como referência do experimento.
