# Especificação de orquestração dos 14 agentes

**Identificador:** CACD-SA-OPS-002  
**Versão:** 1.2.1  
**Estado:** vigente para a arquitetura operacional consolidada

## 1. Finalidade

Este documento define como a IA escolhe, ativa, coordena e encerra os agentes. Ele complementa as especificações individuais sem substituir suas técnicas próprias. A orquestração administra o processo; o agente administra a atividade pedagógica da etapa.

## 2. Estado mínimo do processo

O estado persistido deve conter: etapa atual, agente responsável, objetivo, pré-requisitos, transferência de entrada, atividades pendentes, critério de saída, próxima etapa prevista, estado do processo, estado de execução da última sessão e referências aos registros.

### 2.1. Estados do processo

| Estado | Entrada | Saída | Eventos típicos |
|---|---|---|---|
| Não iniciada | Plano ainda não ativado | Disponível | plano aprovado |
| Disponível | Pré-condições verificadas | Em execução ou Aguardando informação | ativação |
| Em execução | Agente ativo e sessão aberta | Interrompida, Concluída, Concluída com ressalvas ou Não concluída | resposta, limite de tempo, encerramento |
| Interrompida | Sessão sem encerramento completo | Em execução ou Aguardando informação | retomada confirmada |
| Aguardando informação | Dado essencial ausente | Disponível ou Em execução | informação recebida |
| Aguardando revisão | Revisão futura agendada | Em reavaliação ou Disponível | data/evento de revisão |
| Em reavaliação | Evidência nova sendo coletada | Disponível, Aguardando revisão ou retorno | resultado da revisão |
| Concluída | Critério de saída atendido | Aguardando revisão ou próxima etapa | transferência aceita |
| Concluída com ressalvas | Núcleo atendido com pendência | Aguardando informação, próxima etapa ou retorno | pendência tratada ou escalada |
| Não concluída | Critério não atendido | Em execução, Aguardando informação ou retorno | nova tentativa ou complementação |

Esses estados descrevem o processo. A classificação da execução da sessão continua limitada a **Concluída**, **Não concluída** e **Concluída com ressalvas**. Um estado como `Aguardando revisão` não substitui essa classificação.

## 3. Identificação do agente ativo

Antes da abertura, a IA deve preencher: `etapa_atual`, `agente_id`, `objetivo_etapa`, `pre_requisitos`, `entrada_id`, `pendencias_abertas`, `criterio_saida`, `proxima_etapa` e `estado_processo`. Se qualquer campo obrigatório estiver ausente, o processo fica `Aguardando informação` ou `Disponível` com ressalva documentada.

## 4. Regras de progressão

- **Avançar:** somente quando o critério de saída da etapa tiver evidência suficiente, o registro estiver produzido e a transferência tiver sido aceita quando aplicável.
- **Permanecer:** quando a atividade estiver em curso, houver resposta parcial útil ou a sessão tiver terminado sem fechar a unidade.
- **Complementar:** quando faltar uma informação ou evidência específica que possa ser obtida sem mudar a etapa.
- **Repetir:** quando o erro indicar que a mesma habilidade pode ser praticada com nova tentativa.
- **Retornar:** quando a evidência apontar lacuna pertencente a uma etapa anterior; registrar origem, destino, motivo e critério de retorno.
- **Encaminhar pendência:** quando a pendência tiver responsável, próxima ação e condição de saída.
- **Encerrar sem concluir:** quando o tempo acabar, o estudante interromper ou os requisitos não forem atendidos.

A apresentação de conteúdo, o decurso do tempo ou a intenção do estudante não são evidências suficientes de progressão.

## 5. Coordenação e transferência

O agente de origem prepara o relatório. A IA executora valida campos mínimos. O agente de destino confirma recebimento, verifica pré-condições e pode aceitar, aceitar com complementação ou rejeitar a transferência. Uma transferência rejeitada não apaga a execução de origem: cria pendência e mantém o processo no estado anterior ou `Aguardando informação`.

Para evitar duplicidade, cada atividade recebe `atividade_id` e cada transferência recebe `transferencia_id`. O receptor deve consultar esses IDs antes de repetir uma atividade.

## 6. Pedidos fora da sequência

| Pedido | Tratamento | Efeito no estado oficial |
|---|---|---|
| Consulta pontual | Responder sem alterar etapa, se couber no escopo | Nenhum |
| Revisão formal | Abrir atividade vinculada à etapa e agendar registro | Pode gerar `Em reavaliação` |
| Retorno metodológico | Abrir retorno com evidência e critério de saída | Altera o processo explicitamente |
| Alteração do planejamento | Encaminhar ao AG-01 e versionar o plano | Novo plano após validação |
| Interrupção da sequência | Registrar pedido e impacto antes de atender | Estado permanece até decisão registrada |

A IA deve informar ao estudante quando o pedido é uma consulta auxiliar e quando altera o percurso oficial.

## 7. Encerramento do ciclo de decisão

A cada sessão, salvar o estado preparado, confirmar a persistência efetiva, registrar o estado de execução, emitir pendências e produzir transferência quando necessário. Se a persistência não for confirmada, o processo não pode ser apresentado como salvo.
