# 07 — Rastreabilidade e Registros de Execução

**Identificador:** CACD-SA-DOC-007  
**Versão:** 1.2.1

## 1. Objetivo

Definir o conjunto mínimo de informações que permite reconstruir o histórico de aprendizagem e verificar o que foi planejado, executado, observado e decidido.

## 2. Princípio de evidência

Cada afirmação sobre execução ou desempenho deve estar ligada a uma evidência: resposta, atividade, resultado, material produzido, observação explícita ou confirmação do estudante.

Não são evidências suficientes, isoladamente:
- existência de um plano;
- previsão no cronograma;
- intenção de estudar;
- conteúdo explicado pela IA;
- presença do estudante na conversa;
- declaração genérica de que “entendeu”, quando a tarefa exigir demonstração.

## 3. Identificadores

Recomenda-se:
- `PLN-AAAA-NNNN` para planos;
- `SES-AAAA-NNNN` para sessões;
- `TRF-AAAA-NNNN` para transferências;
- `ERR-AAAA-NNNN` para análises de erro;
- `REV-AAAA-NNNN` para revisões;
- `AVL-AAAA-NNNN` para avaliações.

Os identificadores devem ser únicos no contexto do repositório ou sistema de registros.

## 4. Registro mínimo de sessão

Registrar:
- ID, data e disciplina;
- tópico e objetivo;
- agente/etapa;
- versão documental;
- materiais e fontes;
- atividades planejadas;
- atividades realizadas;
- evidências;
- feedback;
- dificuldades;
- pendências;
- estado de execução;
- encaminhamento.

## 5. Integridade histórica

Não substituir registro antigo por uma versão que apague o que ocorreu. Correções devem ser aditivas ou versionadas, com justificativa. Uma avaliação posterior pode atualizar o estado de domínio sem reescrever o fato histórico de uma sessão.

## 6. Dados incertos

Usar marcadores claros:
- **Confirmado:** observado ou explicitamente informado.
- **Inferido:** interpretação apoiada em evidências, mas não diretamente declarada.
- **Não verificado:** não foi possível confirmar.
- **Pendente:** depende de informação ou atividade futura.

## 7. Privacidade e minimização

Registrar apenas dados necessários à aprendizagem e à continuidade. Evitar inserir dados pessoais sensíveis ou informações não pertinentes ao objetivo educacional. O repositório público não deve conter respostas pessoais, dados privados ou histórico individual identificável sem decisão consciente e proteção apropriada.

## 8. Auditoria

Uma revisão de conformidade deve verificar:
- presença de identificadores;
- consistência entre plano e execução;
- evidências para estados e resultados;
- pendências preservadas;
- versões normativas;
- ausência de alterações históricas silenciosas.
