# Testes e Resultados — Agente CX Olist

## 1. Objetivo

Este documento registra os testes realizados no protótipo do Agente de Experiência do Cliente (CX), desenvolvido no contexto do Olist IA Agêntica Tech Challenge — Fase 3.

O objetivo dos testes foi verificar se o agente consegue interpretar perguntas em linguagem natural, selecionar ferramentas adequadas, consultar dados de pedidos e avaliações, identificar atrasos e divergências e consolidar evidências de CX. Também foram avaliadas melhorias introduzidas na evolução para a versão V3, especialmente o roteamento automático e a geração determinística do resumo executivo.

> **Escopo:** o protótipo é voltado à análise de CX e ao apoio à tomada de decisão. Não deve ser interpretado como um canal de atendimento individual já integrado ao consumidor ou como um sistema que executa ações operacionais automaticamente.

## 2. Ambiente e dados utilizados

O protótipo foi desenvolvido em notebook Python, utilizando LangChain para a construção do agente e um modelo disponibilizado pela Groq.

| Item | Descrição |
|---|---|
| Ambiente de execução | Google Colab |
| Linguagem | Python |
| Orquestração do agente | LangChain |
| Provedor do modelo | Groq |
| Modelo utilizado nos experimentos | `openai/gpt-oss-120b` |
| Temperatura configurada | 0,1 |
| Base de avaliações | `olist_order_reviews_dataset.csv` |
| Base de pedidos | `olist_orders_dataset.csv` |
| Unidade de análise | Pedido |

As bases utilizadas pertencem ao Brazilian E-Commerce Public Dataset by Olist. As consultas do protótipo relacionam informações de pedidos e avaliações para apoiar a identificação de ocorrências de experiência do cliente.

A chave de API é obtida por meio do mecanismo de secrets do ambiente de execução. Ela não deve ser incluída no notebook ou neste repositório.

## 3. Evolução da implementação

Durante o desenvolvimento, foram avaliadas configurações distintas do agente:

- **Agente CX original:** estrutura com cinco ferramentas, voltada à consulta e análise de informações de experiência do cliente.
- **Protótipo experimental de roteamento:** ampliação da estrutura para testar a seleção automática de ferramentas conforme a intenção da pergunta.
- **Versão V3:** evolução do roteamento, com ferramenta de consolidação para indicadores e resumo executivo, ferramenta de validação de divergências e melhorias no controle conservador da atribuição de criticidade.

A versão V3 é a referência para os resultados descritos neste documento. A configuração experimental intermediária não deve ser confundida com a implementação final documentada.

## 4. Ferramentas e lógica de roteamento

O roteamento foi organizado conforme a intenção identificada na solicitação:

| Tipo de solicitação | Ferramenta direcionada |
|---|---|
| Indicadores, percentuais e resumo consolidado de CX | `consultar_resumo_executivo_cx` |
| Relatos de consumidores, investigação e validação de divergências | `validar_divergencias_cx_v8` |
| Consultas específicas de avaliações, pedidos e regras de análise | Ferramentas originais do agente CX |

A lógica busca evitar que toda pergunta seja tratada pelo mesmo fluxo. Consultas consolidadas são direcionadas à ferramenta de indicadores, enquanto solicitações que exigem investigação de ocorrências e confronto entre dados do sistema e relatos são direcionadas à ferramenta de validação.

O roteamento é uma decisão do agente com base na intenção da pergunta. A documentação não pressupõe que todas as ferramentas sejam executadas em toda interação.

## 5. Testes realizados

### 5.1 Testes de interpretação e consulta

Foram realizados testes exploratórios com perguntas em linguagem natural para verificar a capacidade de:

- Interpretar solicitações relacionadas à experiência do cliente;
- Consultar avaliações e informações de pedidos;
- Identificar pedidos com atraso;
- Investigar divergências entre o status registrado no sistema e o relato do consumidor;
- Consolidar ocorrências e temas de CX;
- Apresentar evidências e limitações da análise.

Os testes também ajudaram a identificar situações em que a resposta do modelo poderia extrapolar as evidências disponíveis.

### 5.2 Testes com subconjunto de 13 pedidos

Foi utilizado um subconjunto de **13 pedidos** associado ao fluxo de alertas para verificar o comportamento da análise e do roteamento em um cenário delimitado.

O teste teve como finalidade observar se o agente direcionava a solicitação ao fluxo adequado e se a análise mantinha o foco nos registros disponíveis.

O número de 13 corresponde ao tamanho do subconjunto avaliado neste teste. Ele não representa o total de pedidos da base Olist, nem deve ser interpretado como uma amostra estatisticamente representativa de toda a operação.

**Registro do resultado:** o histórico disponível confirma a execução desse cenário de teste, mas não preserva nesta documentação os IDs individuais dos 13 pedidos nem uma tabela completa com o resultado de cada registro. Por esse motivo, esses dados não são apresentados como se tivessem sido recuperados.

### 5.3 Testes de roteamento automático

Na versão V3, foram avaliadas solicitações de naturezas diferentes para verificar a seleção da ferramenta correspondente.

O comportamento esperado foi:

1. Identificar a intenção predominante da pergunta;
2. Direcionar consultas de indicadores e consolidação para `consultar_resumo_executivo_cx`;
3. Direcionar relatos e investigação de divergências para `validar_divergencias_cx_v8`;
4. Manter as ferramentas originais para consultas específicas já cobertas pelo agente CX.

O roteamento automático representa uma evolução em relação à seleção manual de ferramentas, pois aproxima a interação do uso esperado de um agente que recebe solicitações em linguagem natural.

### 5.4 Regressão final

Após as correções de classificação, consolidação e governança, foram executadas cinco verificações automatizadas de regressão no notebook.

As verificações avaliam:

- Presença dos 12 pedidos únicos analisados no resumo executivo;
- Preservação das 5 classificações finais esperadas;
- Identificação das 3 categorias de divergência;
- Controle conservador da atribuição de criticidade;
- Indicação da necessidade de validação humana.

Os testes utilizam critérios automatizados em Python para verificar a consistência das informações apresentadas.

Antes da regressão final, também foi executada uma validação de consistência entre os modos detalhado e compacto, confirmando a correspondência dos dados consolidados.

**Resultado da execução — Etapa 87: Regressão final do resumo oficial.**

```text
=== REGRESSÃO FINAL ===
12_pedidos -> True
5_classificacoes -> True
3_categorias_divergencia -> True
criticidade_controlada -> True
validacao_humana -> True

STATUS:
APROVADO
```

Status da validação: **APROVADO — 5 de 5 verificações automatizadas concluídas com sucesso.**

A regressão confirmou a consistência dos critérios definidos para a versão atual da consolidação, incluindo a quantidade de pedidos, classificações, categorias de divergência, controle de criticidade e preservação da validação humana.

A aprovação está limitada aos cenários e critérios efetivamente contemplados pelos testes automatizados, não substituindo a avaliação humana dos resultados.

---

## 6. Problemas identificados e melhorias implementadas

Os testes exploratórios foram importantes para identificar limitações na interpretação e consolidação das ocorrências.

| Problema observado | Melhoria implementada |
|---|---|
| Confusão entre não recebimento e recebimento parcial | Reforço da distinção entre o relato do consumidor e o status registrado no sistema |
| Alteração ou inconsistência de classificações entre respostas | Regras de análise mais explícitas e validações no fluxo |
| Classificação de criticidade alta sem evidência suficiente | Controle mais conservador da criticidade |
| Risco de apontar fraude sem sustentação nos dados | Restrição de conclusões que não podem ser comprovadas pelas informações disponíveis |
| Variação do resumo executivo em função da geração do modelo | Implementação de resumo determinístico em Python |

### 6.1 Resumo executivo determinístico

Uma das melhorias relevantes da V3 foi separar a consolidação quantitativa da geração textual do modelo.

O resumo executivo utiliza lógica determinística em Python para produzir informações consolidadas. Essa abordagem reduz a dependência do modelo de linguagem para cálculos e agregações, favorecendo consistência e reprodutibilidade.

A evolução das rotinas de validação, da V4 à V8, incorporou verificações de integridade, classificação de possíveis divergências operacionais, consolidação de temas e distribuição temporal.

A análise temporal utiliza a data de resposta do consumidor à pesquisa de satisfação (`review_answer_timestamp`) e a data efetiva de entrega (`order_delivered_customer_date`). Essa comparação descreve a relação cronológica entre a resposta à pesquisa e a entrega, mas não identifica necessariamente o momento de abertura de uma reclamação ou contato com o SAC.

O modelo permanece responsável por interpretar solicitações, selecionar ferramentas e apoiar a análise qualitativa. Os cálculos e as consolidações definidos por regras são realizados por código sempre que possível.

### 6.2 Controle de criticidade

Também foi aprimorado o tratamento da criticidade. O tratamento da criticidade foi aprimorado para evitar atribuições de gravidade sem evidências suficientes.

Na execução final, a criticidade permaneceu como "Criticidade não determinada" para os 12 pedidos analisados. Essa abordagem preserva a distinção entre indícios, evidências e ocorrências confirmadas, mantendo a necessidade de avaliação humana.

Essa separação é importante para evitar conclusões excessivas, especialmente quando há divergência entre o status sistêmico e a informação apresentada pelo consumidor.

## 7. Resultados observados

A evolução do protótipo demonstrou os seguintes resultados funcionais:

- O agente recebe perguntas em linguagem natural e utiliza ferramentas para consultar informações de pedidos e avaliações.
- O fluxo contempla a identificação de atrasos, relatos de não recebimento e possíveis divergências entre informações sistêmicas e relatos dos consumidores.
- A versão V3 incorpora roteamento automático conforme a intenção da solicitação.
- A consolidação do resumo executivo utiliza lógica determinística em Python.
- A validação final da consolidação considera **12 pedidos únicos**, após a exclusão de um pedido cancelado da identificação de candidatos a divergência de recebimento.
- Foram preservadas **5 classificações finais** e **3 categorias de divergência** na consolidação atualizada.
- A regressão final foi aprovada nas cinco verificações automatizadas.
- Os testes exploratórios contribuíram para tornar a análise de criticidade mais conservadora e reduzir conclusões sem evidência suficiente.

### 7.1 Resumo executivo da consolidação final

O resumo executivo da versão validada apresentou os seguintes resultados:

| Indicador | Resultado |
|---|---:|
| Pedidos únicos analisados | 12 |
| Não recebimento relatado | 9 (75,0%) |
| Recebimento parcial | 1 (8,3%) |
| Atraso relatado | 1 (8,3%) |
| Problema no local de entrega | 1 (8,3%) |

### 7.2 Temas secundários

Foram identificados temas secundários em 7 pedidos, totalizando 8 ocorrências:

| Tema secundário | Ocorrências |
|---|---:|
| Atraso relatado | 3 |
| Solicitação de reembolso | 3 |
| Problema de comunicação | 2 |
| **Total** | **8** |

As ocorrências secundárias não representam necessariamente pedidos distintos, pois um mesmo pedido pode apresentar mais de um tema.

### 7.3 Classificações finais

A consolidação apresentou cinco classificações finais:

| Classificação | Pedidos | Percentual |
|---|---:|---:|
| Possível divergência de não recebimento | 8 | 66,7% |
| Possível recebimento parcial | 1 | 8,3% |
| Sem divergência de entrega identificada | 1 | 8,3% |
| Reclamação de atraso | 1 | 8,3% |
| Problema no local de entrega | 1 | 8,3% |
| **Total** | **12** | **100%** |

### 7.4 Distribuição temporal

A análise temporal apresentou a seguinte distribuição:

| Relação temporal | Pedidos | Percentual |
|---|---:|---:|
| Entrega posterior à resposta à pesquisa | 9 | 75,0% |
| Entrega anterior à resposta à pesquisa | 3 | 25,0% |
| **Total** | **12** | **100%** |

A comparação utiliza a data de resposta à pesquisa de satisfação e a data de entrega registrada. Essa relação temporal é descritiva e não comprova, isoladamente, a existência de falha operacional.

### 7.5 Categorias de divergência

A consolidação apresentou três categorias:

| Categoria | Pedidos | Percentual |
|---|---:|---:|
| Possível divergência operacional | 9 | 75,0% |
| Sem divergência operacional identificada | 2 | 16,7% |
| Problema de experiência do cliente | 1 | 8,3% |
| **Total** | **12** | **100%** |

As classificações são indicativas e dependem da análise das evidências disponíveis. Uma possível divergência não representa, por si só, uma falha operacional confirmada.

### 7.6 Governança e criticidade

Na consolidação final:

- Pedidos avaliados: 12.
- Pedidos com criticidade não determinada: 12.
- Gravidade alta, média ou baixa: não atribuída.
- Classificações de divergência: indicativas.
- Priorização de investigação: não comprova gravidade.
- Validação humana: necessária antes de ações operacionais.
- Status do controle: **APROVADO**.

A ausência de atribuição de gravidade representa uma decisão conservadora diante das evidências disponíveis, evitando transformar relatos ou possíveis divergências em ocorrências confirmadas.

Os resultados são restritos à amostra analisada e não permitem generalizações estatísticas para toda a operação da Olist.

---

## 8. Limitações do protótipo

As limitações a seguir devem ser consideradas na interpretação dos resultados:

1. **Escopo de dados:** a análise depende das informações disponíveis nas bases utilizadas. Dados ausentes, desatualizados ou inconsistentes podem limitar a conclusão.
2. **Amostragem:** o teste exploratório inicial utilizou um subconjunto de 13 pedidos. Após os ajustes de classificação e consolidação, a versão final validada considerou 12 pedidos únicos. Esse conjunto delimitado não permite generalizar o desempenho para todos os pedidos da Olist.
3. **Interpretação de divergências:** possíveis divergências identificadas pelo agente são indicativas e não representam falhas operacionais confirmadas.
4. **Análise temporal:** a comparação considera a resposta do consumidor à pesquisa de satisfação e a data de entrega registrada, não a data comprovada de abertura de uma reclamação.
5. **Criticidade:** a gravidade das ocorrências permaneceu não determinada nos 12 pedidos analisados. A priorização de investigação não equivale à atribuição de gravidade.
6. **Dependência de serviços externos:** a execução depende da disponibilidade e dos limites de uso do provedor do modelo.
7. **Validação humana:** análises sensíveis e decisões operacionais devem permanecer sujeitas à revisão humana.
8. **Atendimento individual:** o protótipo ainda não implementa uma jornada completa de resposta individual ao consumidor.
9. **Integração com canais:** não há integração operacional implementada com WhatsApp ou outro canal de atendimento.
10. **Orquestração multiagente:** o acionamento operacional de outros agentes, como Logística ou Seller Success, não está implementado nesta entrega.
11. **Execução de ações:** o protótipo não realiza, de forma autônoma, reembolso, alteração de pedido, contato com vendedor ou outras ações transacionais.

Durante os experimentos com o provedor do modelo também foram observadas limitações de requisição, incluindo respostas de limite de tokens por minuto (429) e de tamanho de requisição (413). Esses eventos devem ser considerados aspectos operacionais do ambiente de experimentação, e não resultados de qualidade do agente.

---


## 9. Governança e cuidados de uso

Para uma evolução segura do protótipo, recomenda-se manter os seguintes princípios:

- Utilizar evidências rastreáveis para sustentar classificações e conclusões;
- Distinguir relato do consumidor, status sistêmico e ocorrência confirmada;
- Não atribuir fraude ou responsabilidade sem evidências suficientes;
- Manter revisão humana para decisões de impacto sobre clientes;
- Proteger credenciais e dados potencialmente pessoais;
- Separar cálculos determinísticos da interpretação produzida pelo modelo;
- Registrar entradas, ferramentas acionadas e saídas para permitir auditoria e reprodução dos testes.

## 10. Como reproduzir os testes

1. Acesse o notebook `agente_cx_olist.ipynb` no repositório.
2. Abra o notebook no Google Colab.
3. Disponibilize os arquivos de dados esperados pelo notebook.
4. Configure a chave da Groq nos secrets do Colab, utilizando o nome de variável esperado pelo código.
5. Execute as células na sequência indicada.
6. Reexecute as perguntas de teste e observe as ferramentas selecionadas, os resultados e as evidências retornadas.
7. Compare o comportamento com os critérios descritos nas seções de roteamento, regressão e limitações deste documento.
8. Execute a **Etapa 87 — Regressão final do resumo oficial** e verifique as cinco verificações automatizadas e o STATUS apresentado ao término da execução.

A reprodução depende da disponibilidade das bases, das bibliotecas e do modelo configurado no momento da execução. Versões de dependências ou modelos podem mudar ao longo do tempo.

## 11. Conclusão

Os testes realizados demonstram a evolução do Agente CX de uma estrutura de consulta e análise para um protótipo com roteamento automático de solicitações, validação de divergências e consolidação determinística de resultados.

A versão V3 representa uma evolução funcional relevante para a Fase 3: além de estruturar o comportamento do agente, o projeto passou a contemplar execução, testes exploratórios, correções e verificações automatizadas de regressão.

Após os ajustes na identificação de candidatos e na consolidação dos dados, a versão final passou a considerar 12 pedidos únicos, preservando cinco classificações finais e três categorias de divergência.

A regressão final foi aprovada nas cinco verificações automatizadas, confirmando os critérios definidos para a versão atual do protótipo. O controle de criticidade permaneceu conservador, sem atribuição de gravidade não sustentada pelas evidências, e a validação humana foi mantida como requisito para decisões operacionais.

O resultado deve ser entendido como um protótipo funcional de apoio à análise de experiência do cliente, ainda não como uma solução completa de atendimento omnicanal ou uma arquitetura multiagente operacional em produção.


---

**Projeto:** Olist IA Agêntica Tech Challenge — Fase 3  
**Componente:** Agente de Experiência do Cliente (CX)  
**Versão documentada:** Agente V3 — roteamento automático; cadeia determinística de validação e consolidação V4–V8.
