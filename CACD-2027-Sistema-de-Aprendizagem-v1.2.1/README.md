# CACD 2027 — Sistema de Aprendizagem

**Versão documental:** 1.2.1  
**Estado:** consolidado documentalmente e preparado para piloto controlado.  
**Natureza:** infraestrutura documental, metodológica e operacional para aprendizagem assistida por IA.

## Finalidade

O sistema orienta uma IA na condução de um processo de aprendizagem para o CACD, preservando a participação ativa do estudante, a especialização de 14 agentes, a rastreabilidade das evidências e a separação entre conhecimento, método e execução. Não é um curso estático, aplicativo convencional ou coleção de prompts independentes.

## Arquitetura

- **Conhecimento:** conteúdos, fontes, disciplinas e estruturas conceituais.
- **Método:** fundamentos, agentes, protocolos, critérios e governança.
- **Execução:** sessões, respostas, evidências, pendências, transferências, revisões e avaliações.

A orquestração identifica o agente e o estado do processo. A execução pedagógica segue a especificação do agente. Os registros privados preservam o histórico individual.

## Ciclo e agentes

O ciclo mantém 14 fases: planejamento, arquitetura, engenharia didática, diagnóstico, leitura exploratória, leitura analítica, reconstrução, fixação, aplicação, exercícios, correção, revisão, integração e avaliação de domínio. Cada fase possui um agente correspondente em `agentes/AG-01` a `agentes/AG-14`.

## Orquestração e persistência

`ESPECIFICACAO_DE_ORQUESTRACAO.md` define estados do processo, ativação, progressão, retorno e coordenação. `ESPECIFICACAO_DE_PERSISTENCIA_E_REGISTROS.md` separa o repositório público, a base disciplinar e o histórico privado. `PROTOCOLO_DE_RECUPERACAO_DE_CONTEXTO.md` define a retomada. `CONTRATO_CENTRAL_DE_TRANSFERENCIA.md` define a interoperabilidade.

A persistência está especificada, mas o ambiente concreto de histórico privado ainda não está configurado neste pacote. A IA não deve afirmar que salvou ou recuperou dados sem evidência da operação.

## Como iniciar uma sessão

1. Ler os fundamentos, governança, arquitetura, orquestração e protocolo geral.
2. Identificar versão, disciplina, tema, etapa e agente.
3. Recuperar registro e transferência anteriores, quando houver ambiente configurado.
4. Confirmar pré-condições e objetivo com o estudante.
5. Conduzir a atividade específica do agente.
6. Registrar respostas, evidências, estado de execução e pendências.
7. Transferir somente após validar o contrato e obter confirmação do receptor.

## Governança e privacidade

Normas e modelos pertencem ao repositório público. Respostas, avaliações e dados pessoais pertencem ao histórico privado. A documentação não autoriza publicação automática. Correções devem preservar versões anteriores.

## Estrutura real do pacote

- `CHANGELOG.md`
- `CONTRATO_CENTRAL_DE_TRANSFERENCIA.md`
- `ESPECIFICACAO_DE_ORQUESTRACAO.md`
- `ESPECIFICACAO_DE_PERSISTENCIA_E_REGISTROS.md`
- `INSTRUCOES-DE-UTILIZACAO.md`
- `PROTOCOLO_DE_RECUPERACAO_DE_CONTEXTO.md`
- `README.md`
- `agentes/AG-01-planejamento-delimitacao.md`
- `agentes/AG-02-arquitetura-conhecimento.md`
- `agentes/AG-03-engenharia-didatica.md`
- `agentes/AG-04-diagnostico-cognitivo.md`
- `agentes/AG-05-leitura-exploratoria.md`
- `agentes/AG-06-leitura-analitica.md`
- `agentes/AG-07-reconstrucao-conhecimento.md`
- `agentes/AG-08-fixacao-memorizacao.md`
- `agentes/AG-09-aplicacao-conhecimento.md`
- `agentes/AG-10-exercicios-questoes.md`
- `agentes/AG-11-correcao-analise-erros.md`
- `agentes/AG-12-revisao-retencao.md`
- `agentes/AG-13-integracao-interdisciplinar.md`
- `agentes/AG-14-avaliacao-dominio.md`
- `docs/00-FUNDAMENTOS-DO-SISTEMA.md`
- `docs/01-GOVERNANCA-DOCUMENTAL.md`
- `docs/02-ARQUITETURA-GERAL.md`
- `docs/03-CICLO-PEDAGOGICO-14-ETAPAS.md`
- `docs/04-ARQUITETURA-DOS-AGENTES.md`
- `docs/05-PROTOCOLO-GERAL-DE-EXECUCAO.md`
- `docs/06-PROTOCOLO-DE-TRANSFERENCIA.md`
- `docs/07-RASTREABILIDADE-E-REGISTROS.md`
- `docs/08-AVALIACAO-DE-DOMINIO.md`
- `docs/09-REVISAO-ESPACADA-E-RETENCAO.md`
- `docs/10-GESTAO-DO-CONHECIMENTO-E-FONTES.md`
- `docs/11-INTERACAO-IA-ESTUDANTE.md`
- `docs/12-CRITERIOS-DE-QUALIDADE.md`
- `docs/13-ROADMAP-DE-IMPLANTACAO.md`
- `docs/14-FUNDAMENTACAO-PEDAGOGICA.md`
- `docs/15-PRIVACIDADE-INTEGRIDADE-E-BACKUP.md`
- `governanca/GLOSSARIO.md`
- `governanca/MATRIZ-DE-ESTADOS.md`
- `governanca/MATRIZ-DE-RESPONSABILIDADES.md`
- `modelos/MODELO-ANALISE-DE-ERROS.md`
- `modelos/MODELO-AVALIACAO-DE-DOMINIO.md`
- `modelos/MODELO-PLANO-DE-APRENDIZAGEM.md`
- `modelos/MODELO-REGISTRO-DE-SESSAO.md`
- `modelos/MODELO-RELATORIO-DE-TRANSFERENCIA.md`
- `modelos/MODELO-REVISAO.md`
- `relatorios-validacao/DECLARACAO-DE-PRONTIDAO-PARA-PILOTO.md`
- `relatorios-validacao/MATRIZ-DE-RASTREABILIDADE-DE-TESTES-1.2.1.md`
- `relatorios-validacao/REGISTRO-DE-LIMITACOES-OPERACIONAIS-1.2.1.md`
- `relatorios-validacao/RELATORIO-DE-ALTERACOES-1.2.1.md`
- `relatorios-validacao/RELATORIO-DE-ALTERACOES.md`
- `relatorios-validacao/RELATORIO-DE-AUDITORIA.md`
- `relatorios-validacao/RELATORIO-DE-CONSOLIDACAO-1.2.0.md`
- `relatorios-validacao/RELATORIO-DE-SIMULACAO-INTEGRAL.md`
- `relatorios-validacao/RELATORIO-DE-TESTES-1.2.0.md`
- `relatorios-validacao/RELATORIO-DE-VALIDACAO-1.2.1.md`
- `relatorios-validacao/RELATORIO-DE-VALIDACAO.md`
- `relatorios-validacao/resultado-testes-1.2.1.json`

## Validação

A versão 1.2.1 possui 17 testes aprovados entre verificações estruturais, inspeções documentais e simulações lógicas. Quatro testes permanecem `not_run`: gravação/recuperação reais, sessão com estudante, piloto empírico e avaliação independente.

Os relatórios 1.2.0 foram preservados como históricos. A matriz de rastreabilidade da 1.2.1 distingue execução real, inspeção, simulação e teste não executado.

## Prontidão

A versão está preparada para um piloto controlado, mas não está validada empiricamente. Antes do primeiro uso real, é necessário configurar o histórico privado, controle de acesso, backup, autorização do piloto e procedimento de evidência.

## Histórico

- **1.2.1:** revisão corretiva, taxonomia de testes, matriz de rastreabilidade, limitações e preparação para piloto.
- **1.2.0:** arquitetura operacional consolidada.
- **1.1.0:** consolidação documental para validação.
- **1.0.0:** baseline documental inicial.
