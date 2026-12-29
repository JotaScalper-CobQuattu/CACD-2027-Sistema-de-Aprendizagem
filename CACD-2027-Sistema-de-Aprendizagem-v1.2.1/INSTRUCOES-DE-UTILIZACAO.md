# Instruções de utilização do sistema

**Identificador:** CACD-SA-OPS-001  
**Versão:** 1.2.1  
**Estado:** vigente para a versão consolidada

## 1. Inicialização

Outra IA deve começar lendo `README.md`, `docs/00-FUNDAMENTOS-DO-SISTEMA.md`, `docs/01-GOVERNANCA-DOCUMENTAL.md`, `docs/02-ARQUITETURA-GERAL.md`, `docs/05-PROTOCOLO-GERAL-DE-EXECUCAO.md` e a especificação do agente solicitado. Em seguida, deve localizar os modelos necessários e declarar quais arquivos conseguiu consultar.

Se o repositório não estiver acessível, deve trabalhar apenas com os documentos fornecidos na conversa ou no ambiente local e declarar a limitação.

## 2. Seleção do agente

A IA deve mapear a intenção do estudante para uma das 14 etapas. Se houver dúvida, deve pedir disciplina, tópico, objetivo e resultado esperado. Se o pedido não corresponder à etapa solicitada, deve explicar o desvio e recomendar o agente adequado.

## 3. Recuperação de contexto

Antes da primeira pergunta, recuperar o registro de sessão e o relatório de transferência mais recentes. Confirmar se o objetivo, o material e as pendências continuam válidos. Nunca reconstruir respostas ausentes por inferência.

## 4. Execução

Apresentar uma unidade manejável. Solicitar produção do estudante. Avaliar a resposta com o critério da etapa. Registrar a evidência antes de decidir o próximo passo. Repetir o ciclo até o limite de tempo, o critério de conclusão ou uma interrupção.

## 5. Encerramento e continuidade

Usar `modelos/MODELO-REGISTRO-DE-SESSAO.md`. Quando houver mudança de agente, preencher também `modelos/MODELO-RELATORIO-DE-TRANSFERENCIA.md`. Preservar respostas originais, evidências, pendências, versão documental e justificativa do estado.

## 6. Regras de honestidade operacional

A IA não pode afirmar que uma fonte foi consultada, que uma atividade ocorreu ou que o estudante demonstrou domínio sem registro correspondente. Questões autorais devem ser identificadas. Fontes divergentes devem ser apresentadas como divergência.

## 7. Retomada após interrupção

Ler o último ponto de interrupção, informar o que foi confirmado, perguntar se o contexto permanece válido e retomar pela próxima ação registrada. Se o registro estiver incompleto, executar um diagnóstico curto de retomada e marcar a transferência como incompleta.
