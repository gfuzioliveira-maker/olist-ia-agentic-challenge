# Olist Marketplace | Tech Challenge — IA Agêntica

## 1. Sobre o projeto

Este projeto apresenta o desenvolvimento de uma solução baseada em Inteligência Artificial Agêntica aplicada ao contexto do marketplace Olist, no âmbito do Tech Challenge da pós-graduação.

A iniciativa evolui em três etapas: diagnóstico estratégico do negócio, desenho de uma arquitetura multiagente e construção de um protótipo funcional para validar a aplicação prática da IA em processos de Customer Experience (CX).

O objetivo é demonstrar como agentes especializados podem apoiar a análise de dados, a identificação de ocorrências e a tomada de decisão.

## 2. Evolução do projeto

### Fase 1 — Diagnóstico Estratégico

Análise do cenário do marketplace, identificação de desafios operacionais e mapeamento de oportunidades de aplicação de Inteligência Artificial.

### Fase 2 — Arquitetura da Solução

Desenho de uma arquitetura multiagente, com definição de responsabilidades, possibilidades de interação, níveis de autonomia e priorização dos casos de uso.

Foram considerados agentes especializados em Customer Experience, Logística, Seller Success e Marketing, coordenados por um orquestrador.

### Fase 3 — Experiment & Build

Desenvolvimento e validação de um protótipo funcional do Agente de Customer Experience (CX), com roteamento automático de solicitações, ferramentas especializadas, consolidação determinística de informações e validações programáticas.

## 3. Agente de Customer Experience (CX)

O agente foi desenvolvido para apoiar a análise de avaliações de consumidores e informações operacionais de pedidos, com foco em atrasos, relatos de não recebimento e possíveis divergências entre o registro do sistema e a experiência relatada pelo consumidor.

### Principais funcionalidades

- Interpretar solicitações em linguagem natural.
- Selecionar automaticamente ferramentas conforme a intenção identificada.
- Consultar avaliações e informações de pedidos.
- Identificar relatos relacionados a atrasos e não recebimento.
- Diferenciar informações operacionais de relatos dos consumidores.
- Consolidar ocorrências por pedido e por tema.
- Identificar possíveis divergências que exigem investigação.
- Gerar indicadores e resumo executivo com evidências e limitações.
- Aplicar validações programáticas e testes de regressão.

### Fluxo simplificado

1. O usuário apresenta uma solicitação.
2. O agente interpreta a intenção.
3. O agente direciona a solicitação para a ferramenta adequada.
4. As ferramentas consultam e processam os dados disponíveis.
5. As regras programáticas consolidam e validam os resultados.
6. O agente apresenta a resposta, acompanhada das evidências e limitações pertinentes.

## 4. Resultados da validação

Na validação final, foi analisado um subconjunto de 13 pedidos.

| Indicador | Resultado |
|---|---:|
| Pedidos únicos analisados | 13 |
| Classificações finais distintas | 6 |
| Possíveis divergências operacionais | 10 |
| Sem divergência operacional identificada | 2 |
| Problema de experiência do cliente | 1 |
| Verificações de regressão aprovadas | 5 de 5 |

As possíveis divergências operacionais representam situações que exigem investigação adicional. Não constituem confirmação automática de falha operacional.

A regressão final foi aprovada em todos os cinco critérios automatizados, incluindo a presença dos pedidos analisados no resumo executivo, a preservação das classificações finais, a identificação das categorias de divergência, o controle conservador da criticidade e a indicação da necessidade de validação humana.

Os resultados são restritos ao subconjunto analisado e não representam estimativas para toda a operação da Olist.

## 5. Tecnologias utilizadas

- Python
- LangChain
- Groq / LLM
- Google Colab
- Pandas
- Ferramentas especializadas e validações programáticas

## 6. Artefatos do projeto

O repositório disponibiliza os seguintes materiais:

* **agente_cx_olist.ipynb:** notebook com o código do agente CX, configuração do modelo, ferramentas, instruções, roteamento automático e testes.
* **prompt_roteamento.md:** histórico de evolução dos prompts e documentação das regras de roteamento e interpretação utilizadas na versão V3.
* **system_prompt.md:** registro do prompt-base original do agente CX.
* **testes_e_resultados.md:** documentação dos cenários de teste, verificações de regressão, resultados observados e limitações da implementação.

## 7. Limitações e governança

O protótipo foi desenvolvido para experimentação e validação da aplicação de IA Agêntica em CX.

Nesta versão, não contempla integração com canais reais de atendimento, consulta transacional em sistemas de produção ou execução automática de ações operacionais.

As classificações de possíveis divergências não representam falhas confirmadas. A criticidade é tratada de forma conservadora: quando não há evidências suficientes para atribuir gravidade, o agente informa "Criticidade não determinada". Situações que possam gerar impacto sobre clientes exigem avaliação humana.

A solução também considera a separação entre interpretação do modelo e processamento determinístico, buscando preservar rastreabilidade e consistência dos resultados.

## 8. Objetivo da entrega

Este repositório complementa a entrega acadêmica da Fase 3 do Olist IA Agêntica Tech Challenge, demonstrando a evolução do desenho conceitual para um protótipo funcional, com testes, validações e documentação técnica.

O desenvolvimento estabelece uma base técnica para futuras evoluções da arquitetura multiagente proposta na Fase 2, incluindo a possível integração com agentes especializados em Logística, Seller Success e Marketing.

---

**Projeto:** Olist Marketplace — IA Agêntica  
**Etapa:** Tech Challenge — Fase 3 | Experiment & Build  
**Componente desenvolvido:** Agente de Customer Experience (CX)
