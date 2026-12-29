# 01 — Governança Documental

**Identificador:** CACD-SA-DOC-001  
**Versão:** 1.2.1

## 1. Objetivo

Estabelecer hierarquia, autoridade, controle de mudanças e regras de interpretação para os documentos do Sistema de Aprendizagem CACD 2027.

## 2. Hierarquia documental

Em caso de conflito, aplicar a seguinte ordem, ressalvadas decisões formais posteriores do responsável pelo projeto:

1. **Fundamentos e princípios:** definem finalidade, limites e princípios invioláveis.
2. **Governança:** define como normas são interpretadas, alteradas e versionadas.
3. **Arquitetura geral:** define componentes e relações do sistema.
4. **Protocolos transversais:** definem execução, transferência, registro e avaliação.
5. **Arquitetura pedagógica:** define o ciclo de aprendizagem.
6. **Especificações dos agentes:** detalham responsabilidades e procedimentos particulares.
7. **Modelos e instrumentos:** padronizam a documentação das execuções.
8. **Registros de execução:** documentam fatos de uma sessão; não alteram normas.

Uma especificação de agente não pode revogar regra transversal. Um modelo não pode alterar critérios normativos. Um registro de execução não cria precedente normativo automaticamente.

## 3. Autoridade e responsabilidades

O responsável pelo projeto aprova alterações estruturais, resolve conflitos de interpretação e valida mudanças de escopo. A IA pode propor melhorias, apontar inconsistências e elaborar versões, mas não deve atribuir a si mesma autoridade para ratificar mudanças normativas.

O estudante participa da definição de objetivos e preferências, realiza atividades e pode contestar avaliações. A IA deve registrar divergências relevantes sem apagar o histórico.

## 4. Classes de documento

- **Normativo:** estabelece regras obrigatórias.
- **Arquitetural:** descreve componentes e relações.
- **Especificação:** define comportamento de um agente ou componente.
- **Operacional:** descreve procedimento de execução.
- **Instrumental:** oferece modelo ou formulário de registro.
- **Evidencial:** registra atividade ou resultado observado.
- **Referencial:** reúne fontes, conceitos e materiais de consulta.

Cada documento deve declarar identificador, versão, natureza, estado e escopo.

## 5. Estados documentais

- **Rascunho:** em elaboração, não deve ser tratado como norma vigente.
- **Em revisão:** submetido a avaliação.
- **Aprovado:** ratificado pelo responsável do projeto.
- **Vigente:** versão atualmente aplicável.
- **Substituído:** superado por versão posterior.
- **Arquivado:** preservado para histórico, sem aplicação operacional.

Enquanto não houver ratificação explícita, os documentos deste pacote são uma baseline inicial proposta para validação.

## 6. Versionamento

Adotar versionamento semântico:
- MAJOR: mudança incompatível em princípios, arquitetura ou contratos;
- MINOR: inclusão compatível de processos, critérios ou capacidades;
- PATCH: correção editorial, esclarecimento ou ajuste sem alteração de sentido.

Toda mudança relevante deve registrar:
- documento e versão anterior;
- motivo;
- descrição da alteração;
- impacto sobre agentes, protocolos e registros;
- necessidade de migração;
- responsável e data de aprovação.

## 7. Regras de alteração

1. Não sobrescrever silenciosamente decisões anteriores.
2. Não apagar evidências históricas para adequar registros a uma regra nova.
3. Quando um protocolo mudar, identificar agentes e modelos afetados.
4. Mudanças incompatíveis exigem nota de migração.
5. Não considerar uma sugestão da IA como norma aprovada.
6. Manter documentos substituídos acessíveis no histórico do Git.

## 8. Resolução de conflitos

Ao encontrar conflito:
1. identificar os documentos e trechos envolvidos;
2. classificar o conflito (hierarquia, escopo, temporalidade ou ambiguidade);
3. aplicar a hierarquia documental;
4. se persistir dúvida, suspender apenas a decisão afetada;
5. apresentar alternativas e impacto ao responsável;
6. registrar a decisão.

## 9. Controle de acesso e integridade

O repositório deve manter histórico de commits. Alterações normativas devem ser revisáveis. Sempre que possível, usar branch de trabalho e pull request para mudanças estruturais. A IA não deve afirmar que publicou ou alterou arquivos sem confirmação da operação.

## 10. Critério de conformidade

Um documento está em conformidade quando tem identidade, escopo, versão, estado, relações documentais e linguagem suficientemente clara para execução sem depender de interpretação arbitrária.
