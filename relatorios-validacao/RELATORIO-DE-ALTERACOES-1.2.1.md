# Relatório de alterações — versão 1.2.1

## Correções realizadas

| Documento/área | Situação anterior | Problema | Correção | Verificação |
|---|---|---|---|---|
| README | referências da 1.2.0 e árvore parcial | versão e estrutura podiam divergir | README reescrito com árvore gerada da versão 1.2.1 | teste A-01/B-01 |
| Taxonomia de testes | D-01 empírico aparecia como aprovado | resultado “Não realizado” contradizia `passed` | novo resultado usa `not_run`; registro histórico preservado | matriz de testes |
| C-04/C-05 | simulados descritos como teste funcional | não havia gravação/recuperação em ambiente real | classificados como simulação lógica, com limitação explícita | matriz C-04/C-05 |
| Persistência | arquitetura definida, ambiente não declarado | risco de presumir configuração | seção de situação de implementação adicionada | inspeção B-02 |
| Agentes 01,02,03,04,08,09,13,14 | procedimentos específicos ainda breves | necessidade de critérios verificáveis | blocos especializados adicionados | inspeção individual |
| Histórico | relatórios anteriores podiam ser lidos fora do contexto | risco de confundir versões | cabeçalho histórico adicionado sem alterar conteúdo | B-01 |

## Preservação

A versão 1.2.0 e seus resultados permanecem no histórico do pacote. A correção de classificação é registrada apenas nos artefatos 1.2.1; não reescreve o resultado original.
