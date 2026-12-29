> **Registro histórico da versão 1.2.0.** Este documento não é o relatório de validação da versão 1.2.1.

# Relatório de auditoria documental

**Objeto:** pacote CACD 2027 — Sistema de Aprendizagem v1.0.0  
**Resultado:** base coerente, porém não operacionalmente consolidada

## Situação inicial

A baseline continha 39 arquivos Markdown, 14 especificações de agentes, protocolos, modelos e governança. O repositório GitHub público consultado estava na branch `main`, com um único commit inicial e apenas `README.md`; portanto, não foi tratado como fonte documental equivalente ao pacote local.

## Achados e providências

| ID | Criticidade | Achado | Providência |
|---|---|---|---|
| AUD-01 | Alto | Não havia instrução operacional completa para outra IA iniciar, recuperar contexto e retomar interrupções. | Criado `INSTRUCOES-DE-UTILIZACAO.md`. |
| AUD-02 | Alto | Os 14 agentes compartilhavam grande parte do contrato e não explicitavam responsabilidades e decisões próprias. | Adicionadas responsabilidades e critérios específicos a cada agente. |
| AUD-03 | Alto | O modelo de sessão não tinha ID, proveniência por evidência, status do dado nem critério de saída de pendência. | Modelo de sessão reconstruído. |
| AUD-04 | Médio | Tratamento de exceções aparecia disperso e não formava uma tabela de decisão executável. | Adicionada seção de decisões em `docs/02-ARQUITETURA-GERAL.md`. |
| AUD-05 | Médio | A fundamentação pedagógica era mencionada, mas não separava fontes, decisões próprias e hipóteses. | Criado `docs/14-FUNDAMENTACAO-PEDAGOGICA.md`. |
| AUD-06 | Médio | Não existiam relatórios de auditoria, validação ou alterações da consolidação. | Criados os três relatórios em `relatorios-validacao/`. |
| AUD-07 | Baixo | README e manifesto não descreviam os artefatos novos nem a versão consolidada. | Atualização realizada após a validação estrutural. |

## Problemas não resolvidos

Não foi realizada validação empírica com estudantes. Também não foi feita publicação ou alteração no GitHub, pois o repositório consultado não foi modificado. A eficácia pedagógica da sequência e dos intervalos de revisão permanece uma hipótese a ser avaliada em piloto.

## Revisão na versão 1.2.0

As classificações anteriores foram revistas. Os testes de palavras da versão 1.1.0 foram mantidos como evidência histórica, mas não são tratados isoladamente como prova funcional. A versão 1.2.0 acrescenta entradas, procedimentos, resultados esperados e observados na simulação integral e nos testes funcionais.
