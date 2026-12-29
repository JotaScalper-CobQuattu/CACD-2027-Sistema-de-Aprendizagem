# Contrato central de transferência e interoperabilidade

**Identificador:** CACD-SA-OPS-005  
**Versão:** 1.2.1  
**Estado:** vigente

## 1. Regra de autoridade

O protocolo geral e este contrato definem os campos e estados mínimos. A especificação de cada agente define o conteúdo pedagógico específico. Em conflito, prevalece a hierarquia documental de `docs/01-GOVERNANCA-DOCUMENTAL.md`; a divergência deve ser registrada.

## 2. Campos do relatório

| Campo | Obrigatório | Condicional | Regra de preenchimento |
|---|---:|---:|---|
| `transferencia_id` e `execucao_id` | Sim | Não | IDs estáveis e únicos |
| Disciplina, tema, origem e destino | Sim | Não | Identificar etapa e agente |
| Objetivos e conteúdos trabalhados | Sim | Não | Descrever escopo efetivo |
| Materiais e fontes | Sim | Não | Registrar versão ou ausência |
| Atividades realizadas | Sim | Não | Separar proposta de execução |
| Respostas do estudante | Sim | Não | Preservar produção relevante |
| Evidências observadas | Sim | Não | Vincular ao que demonstram e às limitações |
| Resultados e estado de execução | Sim | Não | Usar somente os três estados oficiais |
| Dificuldades e erros | Não | Sim | Obrigatório se houver |
| Pendências | Sim | Não | Informar responsável, próxima ação e saída |
| Critérios de progressão | Sim | Não | Explicar por que pode avançar ou não |
| Recomendações | Sim | Não | Próximo passo concreto |
| Revisões programadas | Não | Sim | Obrigatório quando houver revisão |

## 3. Validação e recebimento

O receptor aplica esta sequência:

1. Conferir IDs, origem, destino e versão normativa.
2. Verificar campos obrigatórios e coerência entre evidência, resultado e estado.
3. Conferir pré-condições de sua etapa.
4. Responder com `Recebida e aceita`, `Recebida com complementação` ou `Rejeitada`.
5. Registrar motivo, campos faltantes e próxima ação quando não aceitar integralmente.

A transferência só é concluída quando o recebimento for confirmado. A confirmação não transforma uma atividade pendente em concluída.

## 4. Recuperação e rejeição

Transferência interrompida permanece aberta com seu ID. Uma rejeição cria pendência vinculada e mantém a versão original. A complementação cria nova versão ou adendo, preservando o relatório anterior.

## 5. Modelo de interoperabilidade

O relatório não precisa copiar a conversa inteira. Deve conter o contexto suficiente para o próximo agente executar sua etapa, localizar as evidências privadas e entender limites, pendências e critérios de saída.
