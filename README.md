# Olist Marketplace | Tech Challenge — IA Agêntica

## 1. Sobre o projeto

Este projeto apresenta o desenvolvimento de uma solução baseada em Inteligência Artificial Agêntica aplicada ao contexto do marketplace Olist.

A proposta contempla a identificação de oportunidades de transformação, definição de uma arquitetura multiagente e implementação de agentes especializados para apoiar processos de negócio, análise de dados e tomada de decisão.

## 2. Desenvolvimento

### Fase 1 — Diagnóstico Estratégico

Análise do cenário do marketplace, identificação de problemas operacionais e oportunidades de aplicação de Inteligência Artificial.

### Fase 2 — Arquitetura da Solução

Desenho da arquitetura multiagente, definição das responsabilidades dos agentes, possibilidades de interação, níveis de autonomia e priorização dos casos de uso.

### Fase 3 — Implementação

Desenvolvimento e testes de um agente especializado em Customer Experience (CX), com roteamento automático de solicitações, utilização de ferramentas especializadas e validações programáticas para apoiar a análise das ocorrências.

## 3. Agente CX

O agente CX foi desenvolvido para analisar pedidos com atraso e relatos de não recebimento, utilizando dados do marketplace e ferramentas especializadas.

Entre suas principais funcionalidades estão:

- Consulta de avaliações dos consumidores.
- Análise de indicadores de experiência do cliente.
- Identificação de pedidos com atraso.
- Diferenciação entre status registrado no sistema e relato do consumidor.
- Identificação de registros duplicados entre consultas.
- Classificação individual e consolidação das ocorrências por tema.
- Avaliação do nível de confirmação das evidências.
- Identificação de possíveis divergências entre informações operacionais e relatos dos consumidores.
- Geração de resumo executivo com evidências e limitações.
- Roteamento automático entre fluxos de análise, conforme a natureza da solicitação.

A implementação contempla também validações programáticas e testes de regressão para verificar a consistência das classificações, consolidações e resultados apresentados.

## 4. Resultados da validação

Após os ajustes na identificação de candidatos e na consolidação dos dados, a versão final validada apresentou os seguintes resultados:

| Indicador | Resultado |
|---|---:|
| Pedidos únicos analisados | 12 |
| Classificações finais | 5 |
| Categorias de divergência | 3 |
| Possíveis divergências operacionais | 9 |
| Sem divergência operacional identificada | 2 |
| Problemas de experiência do cliente | 1 |
| Pedidos com criticidade não determinada | 12 |

A regressão final foi aprovada nas cinco verificações automatizadas:

- Quantidade de pedidos analisados.
- Preservação das classificações finais.
- Identificação das categorias de divergência.
- Controle conservador de criticidade.
- Necessidade de validação humana.

**Resultado: 5 de 5 verificações aprovadas.**

As classificações são indicativas e não representam falhas operacionais confirmadas. A criticidade permaneceu não determinada, e a validação humana continua necessária antes de qualquer ação operacional.

Os resultados são restritos à amostra analisada e não representam uma avaliação estatística de toda a operação da Olist.

## 5. Tecnologias utilizadas

- Python
- LangChain
- Groq / LLM
- Google Colab
- Inteligência Artificial Agêntica
- Ferramentas especializadas e validações programáticas

## 6. Artefatos da implementação

O repositório disponibiliza os seguintes materiais:

- **Notebook de implementação:** código do agente CX, configuração do modelo, ferramentas, instruções, roteamento automático e testes.
- **testes_e_resultados.md:** documentação dos cenários de teste, verificações de regressão, resultados observados e limitações.
- **prompt_roteamento.md:** instruções de roteamento automático do agente.
- **system_prompt.md:** instruções-base do agente CX.

## 7. Objetivo

Este repositório complementa a entrega acadêmica, disponibilizando os artefatos técnicos para consulta e avaliação da implementação desenvolvida na Fase 3 do Tech Challenge.

Tech Challenge — Olist | IA Agêntica
