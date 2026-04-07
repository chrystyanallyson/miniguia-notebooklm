# 📊 Miniguia de Estudos: IA e Estatística Aplicada às Apostas Esportivas

Este repositório contém o projeto prático desenvolvido para o desafio da **DIO (Digital Innovation One)** sobre Aprendizagem Ativa com o **NotebookLM**. O foco deste trabalho é utilizar a Inteligência Artificial como uma aliada estratégica na curadoria e análise de dados estatísticos voltados ao mercado de probabilidades esportivas.

---

## 🎯 Contexto e Objetivos

O mercado de apostas esportivas deixou de ser um campo de "palpites" para se tornar um ambiente de análise quantitativa rigorosa. O objetivo deste caderno temático é:

* **Fundamentação Matemática:** Compreender a aplicação da Distribuição de Poisson em esportes de baixa pontuação (futebol).
* **Métricas Avançadas:** Explorar o conceito de *Expected Goals* (xG) como indicador de performance superior ao placar final.
* **Pensamento Crítico:** Utilizar a IA para filtrar vieses cognitivos (como o "vício do favorito") e focar em modelos probabilísticos.

---

## 📚 Curadoria de Fontes

As fontes abaixo foram selecionadas por sua relevância técnica e acadêmica, servindo de base para o treinamento do NotebookLM:

1.  **The Concept of Expected Goals (xG):** Guia técnico sobre o cálculo de probabilidade de conversão de chutes.
2.  **Applying Poisson Distribution in Football Betting:** Artigo da Pinnacle sobre modelagem matemática para previsão de resultados.
3.  **Statistical Thinking in Sports Analytics:** Paper acadêmico (ArXiv) sobre modelos Bayesianos aplicados ao esporte.
4.  **FiveThirtyEight SPI Methodology:** Explicação detalhada do *Soccer Power Index* para ranking de clubes.
5.  **Gestão de Banca e Variância:** Material focado no controle emocional e matemático do capital (Bankroll Management).

---

## 🧠 Engenharia de Prompts e "Cicatrizes"

Abaixo, registro o processo de refinamento das interações com a IA.

| Tentativa | Prompt Utilizado | Resultado da IA | Dificuldade/Aprendizado |
| :--- | :--- | :--- | :--- |
| **#1 (Básico)** | "Quem vai ganhar o jogo entre Time A e Time B hoje?" | Resposta genérica; a IA informou que não faz previsões em tempo real. | A IA não é um vidente, mas um motor de análise de padrões passados. |
| **#2 (Intermediário)** | "Com base no texto sobre xG, quais os 3 fatores que mais influenciam a probabilidade de um gol?" | Listou: distância do chute, ângulo em relação ao gol e parte do corpo utilizada. | Resposta técnica, mas ainda puramente descritiva. |
| **#3 (Avançado)** | "Atue como um analista estatístico. Utilizando a Distribuição de Poisson, explique como calcular a probabilidade de um placar exato de 0-0." | Explicou a aplicação da fórmula. | **Sucesso!** O prompt focado em metodologia gerou valor real. |

---

## 📖 Miniguia de Estudo (Entrega Final)

### 📝 Resumo Estruturado
A análise esportiva moderna diferencia **Resultado** de **Performance**. Enquanto o resultado pode ser influenciado pela sorte (ruído), métricas como xG e posse de bola no terço final são indicadores mais estáveis. A IA permite processar grandes volumes de dados históricos para identificar **Value Bets**.

### 📕 Glossário de Conceitos
* **Odd (Cotação):** Representação numérica da probabilidade. Calculada como $1/P$.
* **Expected Goals (xG):** Qualidade de uma chance criada, variando de 0 a 1.
* **Variância:** Flutuação dos resultados a curto prazo.
* **Backtesting:** Testar seu modelo em dados de temporadas passadas.

### ⚙️ Prompts Reutilizáveis para Revisão
* "Analise os relatórios de defesa das equipes X e Y e identifique a taxa de gols sofridos."
* "Crie um resumo comparativo entre o desempenho 'Home' e 'Away' das fontes fornecidas."
* "Explique o Critério de Kelly e como ele ajuda a definir o tamanho da aposta."

---
*Este projeto foi desenvolvido como parte do currículo da DIO.*
