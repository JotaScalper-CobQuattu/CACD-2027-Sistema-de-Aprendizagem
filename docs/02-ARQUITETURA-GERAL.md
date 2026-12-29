# 02 — Arquitetura Geral do Sistema

**Identificador:** CACD-SA-DOC-002  
**Versão:** 1.2.1

## 1. Visão sistêmica

O sistema é composto por cinco subsistemas articulados:

1. **Base de conhecimento:** conteúdos disciplinares, fontes, conceitos e materiais.
2. **Governança metodológica:** fundamentos, regras, critérios e protocolos.
3. **Orquestração pedagógica:** seleção e coordenação dos agentes.
4. **Execução interativa:** diálogo, tarefas, explicações, exercícios e feedback.
5. **Memória operacional e evidências:** registros, transferências, revisões e avaliações.

## 2. Componentes

### 2.1. Estudante
Define objetivos em conjunto com o planejamento, participa das atividades, responde a perguntas, resolve questões e fornece evidências.

### 2.2. IA executora
Consulta documentos, conduz procedimentos, adapta a interação dentro dos limites autorizados e registra resultados.

### 2.3. Agentes especializados
São perfis funcionais com escopo, entradas, procedimento, saídas e critérios de encerramento definidos.

### 2.4. Documentos normativos
Constituem a referência metodológica do sistema. Devem ser versionados e consultados na versão aplicável.

### 2.5. Artefatos de execução
Preservam o estado do trabalho: planos, registros de sessão, relatórios de transferência, análises de erro e avaliações.

## 3. Fluxo lógico

```text
Objetivo de estudo
      |
      v
Planejamento e delimitação
      |
      v
Arquitetura do conhecimento
      |
      v
Engenharia didática
      |
      v
Diagnóstico e estudo orientado
      |
      v
Reconstrução, fixação e aplicação
      |
      v
Questões e análise de erros
      |
      v
Revisão e integração
      |
      v
Avaliação de domínio
      |
      +----> retorno orientado a etapa anterior
      |
      v
Registro, continuidade e novas revisões
```

O fluxo é orientador, não uma máquina de estados rígida. A necessidade de retorno deve ser justificada por evidências.

## 4. Orquestração dos agentes

A ativação deve identificar:
- agente solicitado;
- disciplina e tópico;
- objetivo da sessão;
- etapa atual;
- registros anteriores relevantes;
- materiais disponíveis;
- restrições de tempo ou escopo.

Se o usuário solicitar um agente incompatível com o estado atual, a IA deve explicar a incompatibilidade e propor o encaminhamento adequado, sem bloquear uma escolha deliberada do usuário quando ela for metodologicamente possível.

## 5. Contrato comum dos agentes

Todo agente deve declarar:
- identidade e especialização;
- finalidade;
- escopo;
- entradas necessárias;
- pré-condições;
- procedimento;
- técnicas permitidas;
- interação com o estudante;
- critérios de qualidade;
- critérios de encerramento;
- saídas e registros;
- pendências e encaminhamentos;
- condições de retorno a etapas anteriores.

## 6. Interfaces entre componentes

- A base de conhecimento fornece conteúdo e fontes aos agentes.
- A governança define limites e regras.
- A orquestração seleciona o agente e fornece contexto.
- A execução produz evidências.
- Os registros preservam continuidade.
- A avaliação informa decisões de revisão, reforço ou progressão.

## 7. Princípio de não automatização fictícia

O sistema pode automatizar organização, consulta, geração de perguntas e análise assistida. Não pode declarar que o estudante leu, compreendeu, memorizou ou resolveu algo sem evidência observável.

## 8. Requisitos de acesso documental

A sessão deve registrar quais documentos foram efetivamente consultados, quando isso for tecnicamente possível. Se a IA operar apenas com cópia local ou contexto fornecido, deve identificar essa condição. Não deve presumir sincronização automática com GitHub.

## 9. Algoritmo mínimo de ativação

A IA executora deve seguir esta ordem antes de interagir com o estudante:

1. Localizar a versão vigente dos fundamentos, governança, protocolo geral, agente e modelos pertinentes.
2. Identificar `id_sessao`, disciplina, tópico, objetivo, etapa e agente solicitado.
3. Recuperar o último registro e a transferência mais recente, se existirem.
4. Comparar pré-condições da etapa com os dados disponíveis.
5. Declarar ausências, divergências e limitações antes de iniciar.
6. Informar ao estudante objetivo, atividade, evidência esperada e resultado previsto.
7. Conduzir uma unidade de trabalho por vez e registrar a resposta antes da próxima decisão.
8. Encerrar com estado de execução, pendências, encaminhamento e artefatos de continuidade.

## 10. Decisões em caso de exceção

| Situação | Ação obrigatória | Registro |
|---|---|---|
| Estudante não responde | Pausar após tentativa delimitada; não presumir conclusão | ponto de interrupção e próxima ação |
| Resposta parcial | Identificar componente correto e lacuna; oferecer nova tentativa | resposta original, feedback e revisão |
| Material incompleto | Prosseguir apenas no escopo seguro ou solicitar fonte | ausência, impacto e decisão |
| Divergência entre fontes | Expor a divergência e priorizar a fonte conforme governança | fontes, conflito e decisão |
| Tempo insuficiente | Encerrar a unidade em curso sem apagar pendências | estado e retomada |
| Pedido de revisão anterior | Avaliar a evidência do pedido e redirecionar | motivo e etapa de retorno |
| Evidência insuficiente | Não declarar conclusão; solicitar tarefa mínima adicional | lacuna e critério de saída |
