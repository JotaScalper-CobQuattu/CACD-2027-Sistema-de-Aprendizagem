# Especificação de persistência e registros

**Identificador:** CACD-SA-OPS-003  
**Versão:** 1.2.1  
**Estado:** vigente para a arquitetura operacional consolidada

## 1. Ambientes

| Ambiente | Conteúdo | Regra de exposição |
|---|---|---|
| A — Repositório público | Normas, arquitetura, agentes, protocolos, modelos, referências e versões | Não contém respostas ou dados pessoais do estudante |
| B — Base disciplinar | Conteúdos, fontes, bibliografias, estruturas, questões e programa | Pode ser pública ou restrita conforme a fonte e a licença |
| C — Histórico privado | Sessões, respostas, resultados, erros, pendências, revisões, transferências e avaliações | Acesso controlado; não publicar automaticamente |

A documentação metodológica pode apontar para um registro privado por ID, mas não deve incorporar seu conteúdo pessoal.

## 2. Identificadores

Usar identificadores estáveis e legíveis: `CACD-<tipo>-<data>-<sequência>`, com tipos `SES`, `DIS`, `TOP`, `ETP`, `AG`, `TRF`, `REV`, `AVA`, `PEN` e `ATV`. O identificador não deve conter nome, e-mail ou outro dado pessoal. A relação entre registros ocorre por IDs e não apenas pelo nome do arquivo.

## 3. Estrutura simples recomendada

```text
historico-privado/
├── indice/ESTADO-ATUAL.md
├── sessoes/AAAA/MM/CACD-SES-...md
├── transferencias/AAAA/MM/CACD-TRF-...md
├── revisoes/AAAA/MM/CACD-REV-...md
├── avaliacoes/AAAA/MM/CACD-AVA-...md
└── pendencias/CACD-PEN-...md
```

Os modelos do projeto continuam em Markdown. JSON pode ser usado para índices ou exportação, desde que o significado dos campos e a versão do esquema sejam registrados. Não é obrigatório banco de dados, API ou aplicativo.

## 4. Estados de persistência

| Estado | Significado | Ação da IA |
|---|---|---|
| Produzido | Conteúdo foi elaborado na sessão | Revisar campos e proveniência |
| Preparado para salvamento | Conteúdo foi formatado e destinado ao local | Executar gravação |
| Efetivamente salvo | Gravação confirmada no ambiente indicado | Registrar local, ID e confirmação |
| Recuperado | Registro foi localizado e lido | Usar como contexto verificável |
| Atualizado | Nova versão foi salva sem apagar a anterior | Registrar relação entre versões |
| Não localizado | Busca não encontrou o registro | Declarar limitação e reconstruir somente o necessário |

A IA só pode usar `Efetivamente salvo`, `Recuperado` ou `Atualizado` quando a operação tiver sido confirmada. Um texto produzido no chat é apenas `Produzido` até ser salvo em um ambiente controlado.

## 5. Integridade e histórico

Cada registro deve preservar `registro_id`, versão, data/hora, origem, autor ou agente, documentos normativos consultados, estado de persistência e relação com a versão anterior. Correções produzem nova versão ou adendo. Não apagar respostas ou decisões históricas para fazer o estado atual parecer melhor.

## 6. Backup e recuperação

O responsável pelo histórico deve manter cópia periódica do ambiente C, testar a restauração e registrar data, escopo e resultado. O backup deve seguir as mesmas regras de acesso. Uma cópia não é considerada recuperável sem teste de leitura.

## 7. Minimização

Registrar somente dados necessários para orientar, avaliar e dar continuidade. Evitar nome completo, contatos, documentos pessoais e informações sensíveis. Quando possível, usar um identificador do estudante separado da documentação pedagógica.


## 8. Situação de implementação desta versão

A arquitetura de persistência está especificada documentalmente. Este pacote não configura banco de dados, API, sincronização automática ou ambiente privado de histórico para o estudante. A estrutura `historico-privado/` é uma recomendação de organização, não uma pasta operacional configurada neste pacote.

O mecanismo de acesso e gravação pela IA depende de configuração do ambiente de execução e de autorização do responsável pelo projeto. Registros manuais devem ser identificados como **registro manual**, com local e confirmação informados. O piloto deve executar e evidenciar gravação, recuperação, comparação de conteúdo e continuidade.
