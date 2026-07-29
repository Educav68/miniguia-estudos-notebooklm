# 📘 Miniguia de Estudos: Finanças Pessoais e Planejamento Financeiro

> **Projeto Prático — Desafio DIO (Digital Innovation One)**  
> *Construção de Caderno Temático no NotebookLM com Análise Crítica, Engenharia de Prompts e Aprendizagem Ativa.*
> *Autor: Eduardo Grübel (11) 99447-7542.*
---

## 📌 1. Contexto e Objetivos

Este repositório é fruto de um desafio prático de **Aprendizagem Ativa com Inteligência Artificial Generativa**, utilizando o **NotebookLM (Google)** como ferramenta de curadoria, engenharia de prompts e síntese do conhecimento.

O tema escolhido foi **Finanças Pessoais e Planejamento Financeiro**, focado no diagnóstico do orçamento doméstico, estratégias de poupança e cálculo prático da **Reserva de Emergência**.

### 🎯 Objetivos de Estudo
1. **Compreender a estrutura de um orçamento doméstico eficiente:** Categorizar gastos em despesas fixas, variáveis, supérfluos e desperdícios.
2. **Dominar o conceito e cálculo da Reserva de Emergência:** Diferenciar a base de cálculo (Custo de Vida vs. Renda Total) para diferentes perfis profissionais.
3. **Mapear a alocação correta da reserva:** Identificar ativos financeiros com liquidez diária, baixo risco e ausência de volatilidade.
4. **Testar e documentar a Engenharia de Prompts (Troubleshooting):** Demonstrar como a qualidade das fontes e a estrutura dos prompts influenciam diretamente a precisão da IA (evitando alucinações).

---

## 📚 2. Curadoria de Fontes

Para alimentar o caderno no NotebookLM, foram selecionadas **5 fontes oficiais e abertas** de instituições de autoridade nacional:

| # | Fonte / Documento | Instituição | Tipo de Conteúdo |
|---|---|---|---|
| **1** | [Caderno de Educação Financeira](https://www.bcb.gov.br/) | Banco Central do Brasil (BCB) | Livro oficial de gestão de finanças pessoais, orçamento e poupança |
| **2** | [E-book de Educação Financeira](https://files.cercomp.ufg.br/) | UFG / Educação Financeira | Guia prático de consumo consciente e prevenção ao endividamento |
| **3** | Cartilha de Planejamento Financeiro e Dívidas | CVM | Mapeamento de despesas, saúde financeira e renegociação de passivos |
| **4** | Guia de Liquidez e Alocação da Reserva | ANBIMA / CVM | Diretrizes de liquidez diária ($D+0/D+1$), risco de crédito e ativos para reserva |
| **5** | Manual do Cálculo da Reserva e Regras Práticas | MEC / Gov. Federal | Metodologia numérica de cálculo para CLT (3-6 meses) e Autônomos (6-12 meses) |

---

## 🛠️ 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Uma das etapas mais valiosas deste projeto foi o processo de **troubleshooting de fontes e prompts**. Inicialmente, ao utilizar apenas links institucionais superficiais, o NotebookLM agiu com estrita fidelidade e recusou-se a inventar dados (demonstrando comportamento *anti-alucinação*). 

Após o refino da curadoria com fontes densas em PDF e texto, testamos três variações estratégicas de prompts:

### 🧪 Matriz de Testes e Evolução dos Prompts

#### **Teste 1: Prompt Baseline (Genérico)**
* **Prompt:** `"O que é planejamento financeiro e qual a importância da reserva de emergência?"`
* **Resultado Obtido:** A IA entregou uma visão geral correta, dividindo despesas (fixas, variáveis e supérfluas), destacando a regra de ouro do orçamento superavitário (Despesas < Receitas) e conceituando a reserva de emergência.
* **Análise:** Bom panorama introdutório, mas sem detalhamento numérico ou citações diretas das fontes.

#### **Teste 2: Prompt Estruturado (Atribuindo Papel e Exigindo Fontes)**
* **Prompt:** `"Atue como um educador financeiro. Com base EXCLUSIVAMENTE nas fontes carregadas, crie um guia rápido para um iniciante sobre Orçamento Familiar e Reserva de Emergência. Estruture a resposta em: 1) Conceitos Chave do Orçamento, 2) Regras Práticas para a Reserva e 3) Onde alocar a reserva. Cite a fonte de onde tirou a informação."`
* **Resultado Obtido:** A IA incorporou a persona, trouxe conceitos profundos como a regra *"Pague-se Primeiro"*, a eliminação de desperdícios e mapeou exatamente quais ativos são **adequados** (Tesouro Selic, CDB Liquidez Diária, Fundos DI) e **inadequados** (Ações, FIIs, Cripto), creditando cada afirmação ao BCB, CVM e ANBIMA.
* **Análise:** A estruturação por tópicos com restrição de escopo aumentou drasticamente a precisão e a usabilidade do material.

#### **Teste 3: Prompt de Desafio Lógico e Cálculo Prático**
* **Prompt:** `"Se uma pessoa ganha R$ 3.000,00 por mês e tem custos fixos essenciais (Custo de Vida) de R$ 2.000,00, qual o valor total exato ideal para a reserva de emergência dela, considerando que ela seja CLT (6 meses) e se ela fosse autônoma (12 meses)? Explique passo a passo o cálculo e aponte o erro comum que as pessoas cometem nesse cálculo, segundo o material."`
* **Resultado Obtido:** A IA executou o cálculo exato:
  * **CLT (6 meses):** R$ 2.000,00 x 6 = R$ 12.000,00
  * **Autônomo (12 meses):** R$ 2.000,00 x 12 = R$ 24.000,00
  * **Erro Comum Mapeado:** Explicou com clareza que o erro mais frequente é calcular a reserva sobre a *Renda Total* (R$ 3.000,00 x 6 = R$ 18.000,00), o que sobrecarrega a meta do poupador com valores de gastos que seriam cortados em um momento de crise.
* **Análise (Cicatriz/Troubleshooting):** O teste provou a capacidade da IA de aplicar lógica matemática contextualizada a partir de regras extraídas estritamente dos documentos do caderno.

---

## 📖 4. Miniguia de Estudo (Entrega Final)

### 📑 Resumo Estruturado das Fontes

#### A. Gestão do Orçamento Doméstico
1. **Mapeamento e Categorização:**
   * **Despesas Fixas:** Gastos essenciais e recorrentes que não oscilam significativamente (aluguel, condomínio, mensalidades).
   * **Despesas Variáveis:** Gastos necessários, mas com montante oscilante conforme o uso (energia, água, feira/supermercado).
   * **Despesas Supérfluas / Lazer:** Gastos não essenciais que podem ser reduzidos ou eliminados em momentos de crise (restaurantes, streamings).
   * **Desperdícios:** Gastos que não geram bem-estar nem satisfazem necessidades e devem ser zerados (multas por atraso, assinaturas não utilizadas).
2. **Princípios Práticos:**
   * **Orçamento Superavitário:** Manter Despesas < Receitas para viabilizar a formação de poupança.
   * **"Pague-se Primeiro":** Separar a quantia da poupança/reserva no momento em que a renda é recebida, e não com o que "sobrar" no final do mês.

#### B. Metodologia da Reserva de Emergência
* **Base de Cálculo:** Deve ser calculada **estritamente sobre o Custo de Vida Mensal** (despesas fixas e essenciais), e não sobre a renda total.
* **Proporção por Perfil:**
  * **Trabalhadores CLT e Servidores Estáveis:** 3 a 6 meses do Custo de Vida (respaldados por FGTS e seguro-desemprego).
  * **Autônomos e Empreendedores:** 6 a 12 meses do Custo de Vida (compensando a volatilidade de receitas).

#### C. Diretrizes de Alocação Financeira
* **Critérios Obrigatórios:** Altíssima Liquidez (D+0 ou D+1), Baixo Risco de Crédito/Mercado e Baixa Volatilidade.
* **Onde Investir:** Tesouro Selic, CDBs de liquidez diária com cobertura do FGC e Fundos DI com taxa de administração baixa.
* **Onde NÃO Investir:** Ações, Fundos Imobiliários, Criptomoedas ou títulos com risco de marcação a mercado.

---

### 📖 Glossário de Conceitos Aprendidos

| Termo | Definição e Aplicação Prática |
|---|---|
| **Custo de Vida Mensal** | Soma de todas as despesas fixas e essenciais necessárias para manter a sobrevivência básica de um indivíduo/família. |
| **Liquidez Diária (D+0 / D+1)** | Capacidade de resgatar o valor investido e disponibilizá-lo em conta no mesmo dia ou no dia útil seguinte. |
| **Orçamento Superavitário** | Condição em que o total de receitas supera o total de despesas (Receitas > Despesas), gerando saldo para investimentos. |
| **Princípio "Pague-se Primeiro"** | Hábito financeiro de priorizar a meta de poupança no dia do recebimento do salário antes de efetuar outros gastos. |
| **Fundo Garantidor de Crédito (FGC)** | Mecanismo de proteção que assegura depósitos e investimentos em CDBs até determinado limite por CPF e instituição. |

---

### 🧰 Toolkit: Prompts Reutilizáveis para Estudos Futuros

Aproveite este conjunto de prompts testados para acelerar novos estudos com o NotebookLM:

1. **Prompt de Síntese em Tabela Comparativa:**
   > `"Com base nas fontes carregadas, crie uma tabela comparativa com os principais conceitos abordados, suas definições e uma aplicação prática para o dia a dia."`

2. **Prompt de Resolução de Problemas / Exemplo Prático:**
   > `"Dado o cenário de um indivíduo com [inserir cenário], aplique as regras e metodologias presentes no material para calcular a melhor solução passo a passo."`

3. **Prompt para Extração de Erros e Alertas:**
   > `"Atue como um especialista e liste todos os erros comuns, armadilhas e alertas citados nas fontes sobre o tema X, explicando como evitá-los."`

---

## 🛠️ Tecnologias e Ferramentas Utilizadas

* **[NotebookLM (Google)](https://notebooklm.google.com/):** Ambiente de inteligência artificial generativa com suporte a fontes restritas (RAG).
* **[GitHub](https://github.com/):** Hospedagem e versionamento da documentação do projeto.
* **Markdown:** Formatação estruturada da documentação.

---

## 👤 Autor

Desenvolvido por **Eduardo Grübel** como projeto prático do Desafio de Código/Projeto da **Digital Innovation One (DIO)**.
