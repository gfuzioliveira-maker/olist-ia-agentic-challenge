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
- **Versão V3:** evolução do roteamento, com ferramenta de consolidação para indicadores e resumo executivo, ferramenta de validação de divergências e melhorias de consistência na avaliação de criticidade.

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

Após as correções da versão V3, foram implementadas cinco verificações automatizadas de regressão no notebook.

As verificações avaliam:

- Presença dos 13 pedidos únicos analisados no resumo executivo;
- Preservação das 7 classificações esperadas;
- Identificação das 4 divergências operacionais;
- Controle da atribuição de criticidade;
- Indicação da necessidade de validação humana.

Os testes utilizam critérios automatizados em Python para verificar a consistência das informações apresentadas.

**Resultado da execução — Etapa 87: Regressão final do resumo oficial.**

```text
=== REGRESSÃO FINAL ===
13_pedidos -> True
7_classificacoes -> True
4_divergencias -> True
criticidade_controlada -> True
validacao_humana -> True

STATUS:
APROVADO
```

**Status da validação: APROVADO — 5 de 5 verificações automatizadas concluídas com sucesso.**

A execução demonstrou conformidade com os critérios definidos para a regressão final, oferecendo evidências de consistência das classificações, identificação de divergências, controle de criticidade e preservação da validação humana.

A aprovação está limitada aos cenários e critérios efetivamente contemplados pelos testes automatizados, não substituindo a avaliação humana dos resultados.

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

O resumo executivo passou a utilizar lógica determinística em Python para produzir informações consolidadas. Essa abordagem reduz a dependência do modelo de linguagem para cálculos e agregações, favorecendo consistência e reprodutibilidade.

O modelo permanece relevante para interpretar solicitações, acionar ferramentas e apoiar a análise qualitativa. Já os cálculos e consolidações definidos por regras devem ser realizados por código sempre que possível.

### 6.2 Controle de criticidade

Também foi aprimorado o tratamento da criticidade. A avaliação deve considerar a gravidade da ocorrência e o nível de confirmação das evidências, sem transformar automaticamente um relato em fato confirmado.

Essa separação é importante para evitar conclusões excessivas, especialmente quando há divergência entre o status sistêmico e a informação apresentada pelo consumidor.

## 7. Resultados observados

A evolução do protótipo demonstrou os seguintes resultados funcionais:

- O agente recebe perguntas em linguagem natural e utiliza ferramentas para consultar informações de pedidos e avaliações.
- O fluxo contempla a identificação de atrasos, relatos de não recebimento e divergências entre informações sistêmicas e relatos.
- A versão V3 incorpora roteamento automático conforme a intenção da solicitação.
- A consolidação do resumo executivo utiliza lógica determinística em Python.
- A regressão final da versão V3 foi aprovada nas cinco verificações automatizadas, conforme resultados apresentados na seção 5.4.
- Os testes exploratórios contribuíram para tornar a análise de criticidade mais conservadora e reduzir conclusões sem evidência suficiente.

Esses resultados demonstram a implementação e a validação funcional de um protótipo de análise de CX. Não representam, por si só, validação em produção, ganho financeiro comprovado ou avaliação estatística de desempenho em escala.

## 8. Limitações do protótipo

As limitações a seguir devem ser consideradas na interpretação dos resultados:

1. **Escopo de dados:** a análise depende das informações disponíveis nas bases utilizadas. Dados ausentes, desatualizados ou inconsistentes podem limitar a conclusão.
2. **Amostragem:** o teste com 13 pedidos é um cenário delimitado e não permite generalizar o desempenho para todos os pedidos da Olist.
3. **Dependência de serviços externos:** a execução depende da disponibilidade e dos limites de uso do provedor do modelo.
4. **Validação humana:** análises sensíveis e decisões operacionais devem permanecer sujeitas à revisão humana.
5. **Atendimento individual:** o protótipo ainda não implementa uma jornada completa de resposta individual ao consumidor.
6. **Integração com canais:** não há integração operacional implementada com WhatsApp ou outro canal de atendimento.
7. **Orquestração multiagente:** o acionamento operacional de outros agentes, como Logística ou Seller Success, não está implementado nesta entrega.
8. **Execução de ações:** o protótipo não realiza, de forma autônoma, reembolso, alteração de pedido, contato com vendedor ou outras ações transacionais.

Durante os experimentos com o provedor do modelo também foram observadas limitações de requisição, incluindo respostas de limite de tokens por minuto (429) e de tamanho de requisição (413). Esses eventos devem ser considerados aspectos operacionais do ambiente de experimentação, e não resultados de qualidade do agente.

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

1. Acesse o notebook `Baixar_Agente_CX_Olist_com_Roteamento_Automático_(_ipynb).ipynb` no repositório.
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

A versão V3 representa uma evolução funcional relevante para a Fase 3: além de estruturar o comportamento do agente, o projeto passou a contemplar execução, testes exploratórios, correções e verificações de regressão.

A aprovação das cinco verificações automatizadas na regressão final reforça a consistência do comportamento do protótipo nos cenários avaliados.

O resultado deve ser entendido como um protótipo funcional de apoio à análise de experiência do cliente, ainda não como uma solução completa de atendimento omnicanal ou uma arquitetura multiagente operacional em produção.

---

**Projeto:** Olist IA Agêntica Tech Challenge — Fase 3  
**Componente:** Agente de Experiência do Cliente (CX)  
**Versão documentada:** V3 — roteamento automático, consolidação determinística e validação de divergências
