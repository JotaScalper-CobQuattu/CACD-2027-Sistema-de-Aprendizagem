# Relatório da simulação integral dos 14 agentes

**Tipo:** simulação funcional documental  
**Não é:** teste empírico com estudante real

## Estado inicial

`processo_id=CACD-SIM-001`; tema fictício de teste: “fontes e formação do sistema internacional”; `ETP-01`; `AG-01`; estado `Não iniciada`; histórico privado vazio para o exemplo.

## Percurso executado

| Passo | Agente | Entrada principal | Saída e evidência | Estado do processo |
|---:|---|---|---|---|
| 1 | AG-01 Planejamento | Objetivo amplo e prazo | Recorte, objetivo observável e plano `PLN-001` | Concluída |
| 2 | AG-02 Arquitetura | Plano `PLN-001` | Mapa de conceitos e pré-requisitos `MAP-001` | Concluída |
| 3 | AG-03 Engenharia | Mapa e restrições | Sequência didática `DID-001` | Concluída com ressalvas |
| 4 | AG-04 Diagnóstico | Sequência e tarefas | Respostas iniciais revelam lacuna em causalidade `DIA-001` | Em reavaliação |
| 5 | AG-05 Leitura exploratória | Material identificado | Estrutura, tese e vocabulário `LEX-001` | Concluída |
| 6 | AG-06 Leitura analítica | Relatório exploratório | Fichamento com evidências e distinções `LAN-001` | Concluída |
| 7 | AG-07 Reconstrução | Fichamento | Explicação autoral com uma lacuna `REC-001` | Concluída com ressalvas |
| 8 | AG-08 Fixação | Conceitos prioritários | Itens de recuperação `FIX-001`; revisão D1 criada | Concluída |
| 9 | AG-09 Aplicação | Conceitos e caso novo | Aplicação inicial falha na relação causal `APL-001` | Retorno ao AG-07 |
| 10 | AG-10 Exercícios | Habilidade delimitada | Questões identificadas e respostas `EXE-001` | Concluída |
| 11 | AG-11 Correção | Respostas e critérios | Erro classificado como relação causal; nova tentativa `ERR-001` | Concluída com ressalvas |
| 12 | AG-12 Revisão | Itens e desempenho | Agenda D0/D1/D7/D14/D30/D60 `REV-001` | Aguardando revisão |
| 13 | AG-13 Integração | Conceitos consolidados | Relação com outra disciplina, com limite explícito `INT-001` | Concluída |
| 14 | AG-14 Avaliação | Evidências acumuladas | Amostra avalia recordação, compreensão, relação, aplicação e resolução `AVA-001` | Concluída com ressalvas |

## Eventos obrigatórios demonstrados

- **Interrupção:** a sessão do AG-06 termina após o fichamento parcial; registro `SES-006` fica `Interrompida` no processo e `Não concluída` na execução.
- **Concluída com ressalvas:** AG-03 e AG-07 entregam o núcleo, mas preservam pendências.
- **Dificuldade:** diagnóstico identifica lacuna em causalidade.
- **Retorno:** AG-09 aponta evidência e retorna ao AG-07 com critério de saída.
- **Transferência:** AG-01 envia `TRF-001`; AG-02 aceita após verificar campos.
- **Recuperação:** uma nova IA localiza o índice, `TRF-001`, pendências e próxima ação antes de abrir a sessão seguinte.
- **Revisão futura:** AG-12 agenda D1, D7, D14, D30 e D60; o processo continua para AG-13 e AG-14.

## Estado final

O processo termina com AG-14 `Concluída com ressalvas`, execução com classificação correspondente, avaliação de domínio separada da conclusão da etapa e pendências de retenção preservadas. O histórico contém IDs relacionados, versões, transferências confirmadas e retorno registrado.

## Critério de interoperabilidade

A simulação é considerada funcionalmente aprovada porque cada saída contém a informação necessária para ativar o próximo agente, as pendências não são apagadas, o retorno possui motivo e critério, e a recuperação não depende da conversa original.
