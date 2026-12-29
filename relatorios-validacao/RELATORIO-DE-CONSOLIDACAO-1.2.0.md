> **Registro histórico da versão 1.2.0.** Este documento não é o relatório de validação da versão 1.2.1.

# Relatório de consolidação operacional — versão 1.2.0

## Escopo

A versão 1.2.0 evolui a baseline 1.1.0 sem reiniciar o projeto. Os fundamentos, as 14 fases, os 14 agentes, os três estados oficiais de execução, os cinco níveis de domínio e o calendário de revisão foram preservados.

## Correções e desenvolvimento

- Criada a especificação de orquestração com identificação do agente, máquina de estados, progressão, retorno e pedidos fora da sequência.
- Criada a especificação de persistência, com separação entre repositório público, base disciplinar e histórico privado.
- Criado o protocolo de recuperação de contexto entre conversas.
- Criado o contrato central de transferência com campos obrigatórios, validação, rejeição e confirmação.
- Atualizado o modelo de transferência para refletir o contrato.
- Criadas regras normativas de privacidade, integridade, backup e correção histórica.
- Mantidas as especificações individuais dos agentes e seus critérios diferenciados da versão 1.1.0.
- Criado percurso simulado integrado dos 14 agentes.

## Decisões arquiteturais

1. Estados do processo não substituem os três estados oficiais da execução.
2. Revisão futura gera estado de acompanhamento, mas não bloqueia a progressão.
3. Persistência efetiva exige confirmação do ambiente de salvamento.
4. Transferência precisa de confirmação do receptor.
5. O histórico privado não é empacotado no repositório público.
6. Markdown continua sendo o formato operacional padrão; JSON é opcional para índices e exportações.

## Estado de prontidão

A versão está apta para publicação documental e para um piloto controlado. Não está homologada empiricamente. Ainda são necessários piloto com estudantes, avaliação independente e testes de retenção para sustentar decisões de eficácia pedagógica.
