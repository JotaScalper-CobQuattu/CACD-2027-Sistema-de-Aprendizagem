# Protocolo de recuperação de contexto

**Identificador:** CACD-SA-OPS-004  
**Versão:** 1.2.1  
**Estado:** vigente para a arquitetura operacional consolidada

## 1. Objetivo

Permitir que uma IA que não participou da sessão anterior retome o trabalho sem depender da memória informal da conversa e sem duplicar registros.

## 2. Ordem de recuperação

1. Identificar a versão normativa disponível e declarar o ambiente consultado.
2. Localizar `ESTADO-ATUAL.md` ou o índice equivalente do histórico privado.
3. Recuperar a sessão mais recente com estado de persistência `Efetivamente salvo`, `Recuperado` ou `Atualizado`.
4. Localizar a transferência mais recente do mesmo tópico e verificar se foi aceita.
5. Listar pendências abertas, revisões futuras e transferências interrompidas.
6. Identificar etapa, agente ativo, atividade em curso e critério de saída.
7. Verificar se os registros têm IDs compatíveis e se não há versão posterior.
8. Apresentar ao estudante um resumo factual curto e confirmar que o contexto permanece válido.
9. Retomar pela próxima ação registrada ou abrir diagnóstico de retomada.

## 3. Resultado mínimo da recuperação

A IA deve produzir internamente ou no registro: `estado_recuperado`, `fonte_do_estado`, `persistencia_confirmada`, `agente_ativo`, `etapa`, `objetivo`, `ultima_atividade`, `pendencias`, `proxima_revisao`, `transferencia_pendente`, `inconsistencias` e `proxima_acao`.

## 4. Casos de exceção

- **Registro não localizado:** declarar o fato, não inventar o histórico e reconstruir somente disciplina, tópico e objetivo com o estudante.
- **Mais de uma versão atual:** comparar IDs e versão; conservar ambas e encaminhar a divergência ao responsável pela governança.
- **Transferência não aceita:** não ativar automaticamente o agente destino; solicitar complementação ou confirmação.
- **Sessão interrompida:** retomar do último ponto persistido, não do último texto aparente da conversa.
- **Pendência vencida:** registrar atraso e decidir se a pendência bloqueia a etapa; revisão futura não bloqueia progressão por si só.
- **Registro produzido, mas não salvo:** repetir a gravação ou entregar o conteúdo para salvamento explícito; não afirmar continuidade garantida.

## 5. Anti-duplicidade

Antes de criar sessão, revisão, transferência ou pendência, procurar o respectivo ID e a combinação de tópico, agente e atividade. Se já existir uma execução, criar adendo ou nova versão. Não duplicar uma atividade apenas porque a conversa foi retomada.

## 6. Encerramento da recuperação

A recuperação termina quando a IA identifica a próxima ação, informa o estudante, registra qualquer divergência e abre a sessão com novo `id_sessao` ou retoma explicitamente a sessão interrompida.


## 7. Limitação atual

Este protocolo define o procedimento, mas não demonstra que um ambiente concreto esteja configurado. A recuperação efetiva só poderá ser declarada após localizar um arquivo ou serviço acessível, ler seu conteúdo, comparar a versão recuperada com a versão salva e registrar a evidência.
