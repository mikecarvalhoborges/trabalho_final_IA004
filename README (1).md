# IA004 — Trabalho Prático (Entrega Final): Pipeline de Modelagem Preditiva

Repositório do Trabalho Prático da disciplina **IA004 — Aprendizado de Máquina Supervisionado** (Especialização em IA Avançada · UFRGS · 2026/2).

**Grupo:** Gabriel Loureiro Figueira, Lucio Francisco Leal Alves e Mike Carvalho Borges

---

## 🎯 1. Objetivo do Modelo

Analisar a ficha cadastral e estrutural de uma escola brasileira no **Censo Escolar 2025** (rede administrativa, estado/região, localização, laboratórios, conectividade, salas, alunos e professores) e responder **Sim (`1`)** ou **Não (`0`)** para a pergunta:

> **"Essa escola terá média geral 600 ou mais no ENEM 2025?"**

- **Base analítica oficial:** **`23.343` escolas** de Ensino Médio presencial (`IN_MEDIACAO_PRESENCIAL == 1`, `QT_MAT_MED > 0` e com no mínimo 10 participantes com as 5 provas válidas no ENEM 2025, `n_all5 >= 10`).
- **Variável Resposta (`Alvo Media 600 Binario` / `Alvo Media 600`):**
  - **Não (`< 600` pontos — `0`):** **19.898 escolas (`85,24%`)**
  - **Sim (`>= 600` pontos — `1`):** **3.445 escolas (`14,76%`)**

### Fonte e Acesso aos Dados Originais

| Base | Fonte | Acesso |
| :--- | :--- | :--- |
| **Censo Escolar da Educação Básica 2025** (microdados, versão 2, julho de 2026) | INEP, Ministério da Educação | [gov.br/inep: microdados do Censo Escolar](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/censo-escolar) |
| **ENEM 2025** (microdados) | INEP, Ministério da Educação | [gov.br/inep: microdados do ENEM](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem) |

---

## 📂 2. Arquivos do Repositório

- `IA004_Entrega_Final.ipynb`: Notebook principal (único notebook do trabalho), já executado, com colunas renomeadas para nomes legíveis (sem *underscore*) e explicações didáticas diretas voltadas para a avaliação da professora:
  - **Entrega Parcial:** as **4 Etapas completas da EDA (Conhecer os Dados — 35% da nota)**, a **Etapa 5 de Pré-Processamento sem vazamento (25%)**, a **Etapa 6 de Modelagem Inicial com validação cruzada** e a **Etapa 7 de Discussão dos resultados**.
  - **Entrega Final (etapas técnicas concluídas):** **Etapa 8 — Pipeline completo anti-vazamento (20%)**, **Etapa 9 — Seleção de atributos com 2 métodos comparados (15%)**, **Etapa 10 — Comparação estatística de 5 modelos com Friedman e Wilcoxon (15%)**, **Etapa 11 — Otimização de hiperparâmetros via `GridSearchCV`, Curva ROC na CV e ajuste de limiar (20%)** e **Etapa 12 — Avaliação final única no conjunto de teste (`4.669` escolas) + serialização (`modelo_final.joblib`)**.
- `modelo_final.joblib` (**~445 KB**): Pacote serializado do campeão (`Gradient Boosting Otimizado` dentro do `Pipeline` completo + RFE 30 colunas + limiar `0,33` + lista das 26 colunas de entrada), pronto para uso na calibração e na Dashboard interativa.
- `Bases de dados/bases_de_dados/base_escolas_enem_censo_2025_23343.csv.gz` (**2,53 MB**): Base analítica oficial compactada (`23.343` escolas x `310` colunas originais), carregada automaticamente via link *Raw* do GitHub no notebook.
- `Bases de dados/bases_de_dados/base_escolas_enem_censo_2025_23343.csv` (**17,53 MB**): Mesma base de 310 colunas em CSV aberto.
- `Bases de dados/bases_de_dados/base_painel_escolas_23343.csv` (**4,21 MB**): Base enxuta apenas com as **32 colunas** selecionadas no DataFrame `df` já renomeadas com nomes legíveis sem *underscore*.
- `requirements.txt`: Lista de pacotes utilizados (`numpy`, `pandas`, `scipy`, `matplotlib`, `seaborn`, `scikit-learn`, `inflate64`).

---

## 📋 3. Tabela de Mapeamento das 32 Colunas do DataFrame `df` (Sem Underscore)

| Nome Legível em `df` (Sem Underscore) | Código Original INEP | Papel no Modelo | Valores Faltantes (`NaN`) | Resultado do Teste Estatístico (Etapa 4) |
| :--- | :--- | :--- | :---: | :--- |
| `Codigo da Escola` | `CO_ENTIDADE` | Identificador (virou índice) | 0 (0,00%) | — |
| `Nome da Escola` | `NO_ENTIDADE` | Identificador (remover do `X`) | 0 (0,00%) | — |
| `Regiao Geografica` | `NO_REGIAO` | Feature Categórica Nominal | 0 (0,00%) | **Diferença Real** (Qui-quadrado = 404,76, V de Cramér = 0,1317) |
| `Estado UF` | `SG_UF` | Feature Categórica Nominal | 0 (0,00%) | **Diferença Real** (Qui-quadrado = 544,78, V de Cramér = 0,1528) |
| `Rede Administrativa` | `TP_DEPENDENCIA` | Feature Categórica Nominal | 0 (0,00%) | **Diferença Real — Muito Forte** (Qui-quadrado = 8383,89, V de Cramér = 0,5993) |
| `Localizacao da Escola` | `TP_LOCALIZACAO` | Feature Categórica Binária | 0 (0,00%) | **Diferença Real** (Qui-quadrado = 243,45, V de Cramér = 0,1021) |
| `Categoria Escola Privada` | `TP_CATEGORIA_ESCOLA_PRIVADA` | Feature Categórica Nominal | **16.859 (72,22%)** | **Diferença Real — Muito Forte** (Qui-quadrado = 8100,30, V de Cramér = 0,5891) |
| `Laboratorio de Ciencias` | `IN_LABORATORIO_CIENCIAS` | Feature Categórica Binária (0/1) | 0 (0,00%) | **Diferença Real** (Qui-quadrado = 561,27, V de Cramér = 0,1551) |
| `Laboratorio de Informatica` | `IN_LABORATORIO_INFORMATICA` | Feature Categórica Binária (0/1) | 0 (0,00%) | **Diferença Real** (Qui-quadrado = 92,78, V de Cramér = 0,0630) |
| `Biblioteca ou Sala de Leitura` | `IN_BIBLIOTECA_SALA_LEITURA` | Feature Categórica Binária (0/1) | 0 (0,00%) | **Diferença Real** (Qui-quadrado = 49,65, V de Cramér = 0,0461) |
| `Quadra de Esportes` | `IN_QUADRA_ESPORTES` | Feature Categórica Binária (0/1) | 0 (0,00%) | **Diferença Real** (Qui-quadrado = 117,03, V de Cramér = 0,0708) |
| `Acesso a Internet` | `IN_INTERNET` | Feature Categórica Binária (0/1) | 0 (0,00%) | **Diferença Real** (Qui-quadrado = 20,58, V de Cramér = 0,0297) |
| `Internet para Alunos` | `IN_INTERNET_ALUNOS` | Feature Categórica Binária (0/1) | 0 (0,00%) | **Sorte / Ruído** (p-valor = 0,1680, V de Cramér = 0,0090) |
| `Internet Banda Larga` | `IN_BANDA_LARGA` | Feature Categórica Binária (0/1) | **162 (0,69%)** | **Diferença Real** (Qui-quadrado = 204,09, V de Cramér = 0,0935) |
| `Alimentacao Escolar` | `IN_ALIMENTACAO` | Feature Categórica Binária (0/1) | 0 (0,00%) | **Diferença Real — Muito Forte** (Qui-quadrado = 7436,84, V de Cramér = 0,5645) |
| `Agua Potavel` | `IN_AGUA_POTAVEL` | Feature Categórica Binária (0/1) | 0 (0,00%) | **Sorte / Ruído** (p-valor = 0,8800, V de Cramér = 0,0010) |
| `Esgoto Rede Publica` | `IN_ESGOTO_REDE_PUBLICA` | Feature Categórica Binária (0/1) | 0 (0,00%) | **Diferença Real** (Qui-quadrado = 756,08, V de Cramér = 0,1800) |
| `Salas Utilizadas` | `QT_SALAS_UTILIZADAS` | Feature Numérica Discreta | 0 (0,00%) | **Diferença Real** (Efeito = +0,4762, maior no grupo Sim) |
| `Salas Climatizadas` | `QT_SALAS_UTILIZA_CLIMATIZADAS` | Feature Numérica Discreta | 0 (0,00%) | **Diferença Real** (Efeito = +0,3765, maior no grupo Sim) |
| `Computadores de Mesa Alunos` | `QT_DESKTOP_ALUNO` | Feature Numérica Discreta | 0 (0,00%) | **Sorte / Ruído** (p-valor = 0,3600, Efeito = +0,0097) |
| `Notebooks para Alunos` | `QT_COMP_PORTATIL_ALUNO` | Feature Numérica Discreta | 0 (0,00%) | **Diferença Real** (Efeito = -0,1096, menor no grupo Sim) |
| `Tablets para Alunos` | `QT_TABLET_ALUNO` | Feature Numérica Discreta | 0 (0,00%) | **Diferença Real** (Efeito = -0,0559, menor no grupo Sim) |
| `Matriculas Educacao Basica` | `QT_MAT_BAS` | Feature Numérica Discreta | 0 (0,00%) | **Diferença Real** (Efeito = +0,0290, p-valor = 0,0062) |
| `Matriculas Ensino Medio` | `QT_MAT_MED` | Feature Numérica Discreta | 0 (0,00%) | **Diferença Real** (Efeito = -0,3800, menor no grupo Sim) |
| `Docentes Educacao Basica` | `QT_DOC_BAS` | Feature Numérica Discreta | 0 (0,00%) | **Diferença Real** (Efeito = +0,3106, maior no grupo Sim) |
| `Docentes Ensino Medio` | `QT_DOC_MED` | Feature Numérica Discreta | 0 (0,00%) | **Diferença Real** (Efeito = -0,1442, menor no grupo Sim) |
| `Turmas Ensino Medio` | `QT_TUR_MED` | Feature Numérica Discreta | 0 (0,00%) | **Diferença Real** (Efeito = -0,4611, menor no grupo Sim) |
| `Razao Aluno por Docente EM` | `RAZAO_ALUNO_DOCENTE_MED` | Feature Numérica Contínua | 0 (0,00%) | **Diferença Real** (Efeito = -0,4358, menor no grupo Sim) |
| `Alunos Participantes ENEM` | `n_all5` | Auxiliar ENEM (remover do `X`) | 0 (0,00%) | — |
| `Media Geral ENEM` | `media_all5` | Alvo Contínuo (remover do `X`) | 0 (0,00%) | — |
| `Alvo Media 600 Binario` | `TARGET_MEDIA_600` | **Variável Resposta `y` (`0` ou `1`)** | 0 (0,00%) | — |
| `Alvo Media 600` | `TARGET_LABEL` | Rótulo texto da resposta (remover do `X`) | 0 (0,00%) | — |

---

## ✅ 4. Resumo das 12 Etapas Concluídas

| Entrega | Etapas | Responsável | Tema |
| :--- | :--- | :--- | :--- |
| Parcial | 1–4 | Mike | EDA completa (visão geral, gráficos, testes estatísticos) |
| Parcial | 5 | Gabriel | Pré-processamento sem vazamento e split treino/teste |
| Parcial | 6–7 | Lúcio | Modelagem inicial com validação cruzada e discussão |
| Final | 8–9 | Gabriel | Pipeline anti-vazamento e seleção de atributos |
| Final | 10 (10.1 a 10.4) | Mike | Comparação estatística de 5 modelos (10 folds), verificação de overfitting + Friedman e Wilcoxon |
| Final | 11 (11.1 a 11.3) | Mike | Otimização de hiperparâmetros (`GridSearchCV`), Curva ROC na CV e ajuste do limiar via CV |
| Final | **12 (12.1 a 12.3)** | **Mike** | **Avaliação final única no conjunto de teste (`4.669` escolas), matriz de confusão, overfitting e `modelo_final.joblib`** |

### ✔️ Etapas 1 a 4 (Mike): Visão Geral e EDA Completa
- **Etapa 1:** União `CO_ESCOLA` (ENEM 2025) e `CO_ENTIDADE` (Censo Escolar 2025) resultando nas **`23.343` escolas** oficiais; renomeação legível das 32 colunas; diagnóstico de `NaN` estruturais (MNAR) e desbalanceamento (`14,76%` *Sim* vs. `85,24%` *Não*).
- **Etapa 2:** Gráficos univariados das 15 categóricas e 11 numéricas com 1 frase síntese por coluna, evidenciando forte assimetria positiva (`Skewness` entre `2,3` e `87,9`).
- **Etapa 3:** Gráficos bivariados contra `Alvo Media 600` (taxa `% Sim` por categoria vs. média nacional de `14,76%` e *boxplots* numéricos).
- **Etapa 4:** Testes de Qui-quadrado (13 de 15 categóricas significativas; `Agua Potavel` e `Internet para Alunos` = ruído) e Mann-Whitney U (10 de 11 numéricas significativas; `Computadores de Mesa Alunos` = ruído).

### ✔️ Etapa 5 (Gabriel): Pré-Processamento Sem Vazamento
- **Resposta e `X`:** `y` = média geral >= 600; removidas as colunas do ENEM e o nome da escola; `Codigo da Escola` virou índice. Restam **26 atributos**.
- **Correções pelas regras do Censo:** código **`88888`** → `NaN` em `20` escolas; `Categoria Escola Privada` = **`Pública`** nas `16.859` públicas; `Internet Banda Larga` = `0` nas `162` escolas sem internet; `Rede Administrativa` em rótulo e `Localizacao Rural` binária.
- **Faltantes simulados (MCAR):** `5%` em 6 colunas (`SEED = 42`), preservando a taxa de `14,76%` de *Sim*.
- **Split estratificado 80/20 travado (MD5 `d91d6585…`):** `18.674` escolas no treino e `4.669` no teste (ambos com `14,76%` de *Sim*).
- **Transformações:** mediana/moda + `log1p` + `RobustScaler` + *One-Hot Encoding* → **`63` colunas**, sem `NaN`.

### ✔️ Etapas 6 e 7 (Lúcio): Modelagem Inicial e Discussão Parcial
- **3 algoritmos padrão (k = 5 folds e Holdout repetido 10×):** Regressão Logística em 1º (`F1 = 0,668 ± 0,018`, `ROC-AUC = 0,942`, `PR-AUC = 0,740`, sem overfitting), KNN em 2º (`F1 = 0,626`) e Árvore de Decisão em 3º (`F1 = 0,600`, overfitting forte `0,400`).
- **Conjunto de teste mantido sem uso.**

### ✔️ Etapas 8 e 9 (Gabriel, Entrega Final): Pipeline Anti-Vazamento e Seleção de Atributos
- **Etapa 8:** `ColumnTransformer` + `Pipeline` com cache (`CACHE_PIPELINE`), reproduzindo as Etapas 5 e 6 com diferença máxima `0`.
- **Etapa 9:** Comparação de **Informação Mútua (filtro)** vs. **RFE (wrapper)** dentro do CV. **Decisão:** **RFE com `30` colunas** (`13` dos `26` atributos originais; removeu as 3 colunas de ruído da EDA), mantendo `F1 = 0,669 ± 0,010` na Logística com menos da metade das colunas e prova anti-vazamento fold a fold.

### ✔️ Etapa 10 (Mike, Entrega Final): Comparação Estatística de 5 Modelos — Friedman e Wilcoxon
- **Etapa 10.1 e 10.2 — 5 Modelos no Pipeline Final e Validação Cruzada Estratificada (`k = 10` *folds*, `FOLDS_10`):**
  - Avaliamos **5 algoritmos** de famílias distintas nas mesmas 10 partições estratificadas (sempre passando `X_train` cru ao `criar_pipeline_final(modelo)`), com *boxplots* comparativos nos 10 *folds*.
- **Etapa 10.3 — Métricas Completas (`média ± desvio padrão`) e Verificação de Overfitting (Treino vs. Validação):**
  - Tabela completa das 6 métricas (`F1`, `ROC-AUC`, `PR-AUC`, `Precisão`, `Recall`, `Acurácia`) + tabela e gráfico dedicados comparando **Treino vs. Validação** (`F1` e `ROC-AUC`):
    1. **Random Forest** *(Aula 08 — Bagging)*: F1 **`0,670 ± 0,021`**, ROC-AUC **`0,946 ± 0,007`**, PR-AUC `0,731 ± 0,024`, Precisão `0,699`, Recall `0,645`, Acurácia `0,906` — **overfitting forte** (`F1 treino = 1,000` vs. `val = 0,670`, Gap `0,330`).
    2. **Regressão Logística** *(Aula 03 — Linear)*: F1 **`0,669 ± 0,014`**, ROC-AUC `0,942 ± 0,005`, PR-AUC **`0,738 ± 0,025`**, Precisão `0,707`, Recall `0,635`, Acurácia `0,907` — **sem overfitting** (Gap `0,008`).
    3. **Gradient Boosting** *(Aula 08 — Boosting)*: F1 `0,646 ± 0,020`, ROC-AUC **`0,945 ± 0,006`**, PR-AUC **`0,738 ± 0,019`**, Precisão `0,720`, Recall `0,587`, Acurácia `0,905` — **overfitting muito baixo** (Gap `0,036`).
    4. **KNN (`k = 5`)** *(Aula 03 — Distância)*: F1 `0,635 ± 0,015`, ROC-AUC `0,913 ± 0,011`, PR-AUC `0,632 ± 0,028`, Precisão `0,660`, Recall `0,612`, Acurácia `0,896` — **overfitting leve/moderado** (Gap `0,116`).
    5. **Árvore de Decisão** *(Aula 07 — Árvore única)*: F1 `0,593 ± 0,018`, ROC-AUC `0,763 ± 0,012`, PR-AUC `0,411 ± 0,019`, Precisão `0,589`, Recall `0,598`, Acurácia `0,879` — **overfitting forte** (Gap `0,407`).
- **Etapa 10.4 — Testes Estatísticos (Friedman + Wilcoxon Signed-Rank, alfa = 0,05):**
  - **Teste de Friedman (global, 5 modelos x 10 folds):** Rejeita a hipótese nula nas 3 métricas — **F1** (`Q = 36,40`, `p-valor = 2,39e-07`), **ROC-AUC** (`Q = 34,24`, `p-valor = 6,65e-07`) e **PR-AUC** (`Q = 33,04`, `p-valor = 1,17e-06`) — comprovando que há diferença real entre os 5 algoritmos (KNN e Árvore ficam claramente para trás).
  - **Teste Pareado de Wilcoxon (1º vs. 2º e 1º vs. 3º):**
    - **Em F1:** 1º Random Forest (`0,6704`) vs. 2º Regressão Logística (`0,6691`) → `W = 26,0`, **`p-valor = 0,9219` (empate estatístico)**; Random Forest vence apenas 4/10 folds. Contra o 3º (Gradient Boosting, `0,6465`), a diferença no limiar 0,5 é real (`p-valor = 0,0020`).
    - **Em ROC-AUC:** 1º Random Forest (`0,9460`) vs. 2º Gradient Boosting (`0,9449`) → `W = 20,0`, **`p-valor = 0,4922` (empate estatístico entre os ensembles)**; porém, Random Forest vence estatisticamente a 3ª colocada Regressão Logística (`0,9418`) com `W = 4,0`, **`p-valor = 0,0137` (diferença real)**.
    - **Em PR-AUC:** 1º Gradient Boosting (`0,7382`) vs. 2º Regressão Logística (`0,7379`, `p-valor = 1,0000`) e 3º Random Forest (`0,7308`, `p-valor = 0,2324`) → **empate estatístico no topo**.
  - **Conclusão para a Etapa 11 (`GridSearchCV`):** Como **Random Forest**, **Regressão Logística** e **Gradient Boosting** formam o pelotão líder empatado (com o Random Forest sofrendo de overfitting por falta de poda e o Gradient Boosting limitado pelo limiar 0,5), a Etapa 11 otimizou esses 3 finalistas sobre o `Pipeline` final (`criar_pipeline_final`) antes da avaliação única no conjunto de teste (`Etapa 12`).

### ✔️ Etapa 11 (Mike, Entrega Final): Otimização de Hiperparâmetros (`GridSearchCV`), Curva ROC na CV e Ajuste de Limiar
- **Atendimento integral ao feedback da avaliação parcial (sem alterar as etapas do Gabriel e do Lúcio):** adicionamos um quadro de rastreabilidade na abertura da Entrega Final e respondemos diretamente a cada ponto da professora dentro da Etapa 11:
- **Etapa 11.1 — `GridSearchCV` dentro do Pipeline Final (apenas `X_train`, 5 folds, `refit="F1"`):**
  - **Árvore de Decisão (diagnóstico direto de poda — ponto 3 do feedback):** ao podar a árvore que decorava o treino (`max_depth = 8`, `min_samples_leaf = 30`, `class_weight = {0: 1, 1: 2}`), o overfitting despencou 93% (`F1 Treino` caiu de `1,000` para `0,703`, Gap de `0,407` para `0,027`), o `F1 Val` saltou de `0,5928` para `0,6761` e o `ROC-AUC` de `0,7626` para `0,9363` — ainda abaixo dos ensembles otimizados.
  - **Regressão Logística** (12 combinações): melhor em `C = 0,1`, `class_weight = {0: 1, 1: 1.5}` → `F1 (5f) = 0,6902 ± 0,0075` (Treino `0,6948`, sem overfitting). Auditoria pós-RFE (ponto 2 do feedback) mostrou que, mesmo após a remoção das 5 colunas redundantes de porte/internet na Etapa 9, a colinearidade residual entre `Matriculas Ensino Medio` e `Matriculas Educacao Basica`/`Turmas` ainda gera efeito parcial de sinal invertido no modelo linear — reforçando a vantagem dos ensembles de árvores.
  - **Random Forest** (12 combinações): melhor em `max_depth = 16`, `min_samples_leaf = 3`, `class_weight = {0: 1, 1: 2}` → `F1 (5f) = 0,6949 ± 0,0153` (poda reduziu fortemente o overfitting).
  - **Gradient Boosting** (8 combinações, `subsample = 0,8`): melhor em `n_estimators = 180`, `learning_rate = 0,1`, `max_depth = 4` → `F1 (5f) = 0,6680 ± 0,0129` no limiar padrão `0,50` (sem distorção de pesos de classe).
- **Etapa 11.2 — Comparação Antes vs. Depois nos Mesmos 10 Folds (`FOLDS_10`) + Wilcoxon:**
  - Todos os 4 modelos evoluíram no limiar `0,50`: **Árvore de Decisão podada** (`F1 = 0,6761`, `Gap = 0,027`), **Random Forest** (`F1 = 0,6980 ± 0,0180`, `Recall = 81,1%`, `ROC-AUC = 0,9481`, Gap caiu 68% de `0,330` para `0,106`), **Regressão Logística** (`F1 = 0,6874 ± 0,0122`, `Gap = 0,007`) e **Gradient Boosting** (`F1 = 0,6669 ± 0,0197`, líder em `PR-AUC = 0,7450`, menor overfitting entre os ensembles `Gap = 0,097`).
  - No teste pareado de Wilcoxon em **ROC-AUC**, tanto Random Forest (`0,9481`) quanto Gradient Boosting (`0,9474`) vencem estatisticamente a Regressão Logística (`0,9417`) e a Árvore podada (`0,9363`, `p-valor = 0,0020`).
- **Etapa 11.3 — Curva ROC na Validação Cruzada (`10 folds`, média ± DP), Trade-offs do Limiar `0,50` (ponto 5 do feedback) e Seleção do Campeão:**
  - Traçamos a **Curva ROC média ± 1 DP nos 10 folds** sobre probabilidades out-of-fold de `X_train` (`18.674` escolas, sem nunca tocar em `X_test`) comparando 3 pontos de operação do **Gradient Boosting (Otimizado)**:
    - **Limiar padrão (`0,50`):** `TPR/Recall = 62,7%`, `FPR = 4,4%`, `Precisão = 71,3%`, `F1 = 0,667` (`1.728` escolas Sim encontradas, `1.028` perdidas).
    - **Limiar ótimo em F1 (`0,33` — Escolhido):** `TPR/Recall = 80,7%` (`+18,0` p.p. de Recall, recuperando `+497` escolas `>= 600`!), `FPR = 8,4%` (sobe apenas `+4,0` p.p.), `Precisão = 62,6%`, **`F1 = 0,7052 ± 0,0161`**.
    - **Índice de Youden na ROC (`0,14`, máximo TPR - FPR):** `TPR/Recall = 94,4%` (`2.603` encontradas), mas `FPR = 15,8%` gera `2.512` alarmes falsos na base 85/15, derrubando a Precisão para `50,9%` e o F1 para `0,661`.
  - **Modelo Campeão (`MODELO_FINAL_OTIMIZADO` + `LIMIAR_OTIMO = 0,33`):** **Gradient Boosting (Otimizado)** (`n_estimators = 180`, `learning_rate = 0,1`, `max_depth = 4`, `subsample = 0,8`), escolhido por unir o **maior F1 (`0,7052`, vence estatisticamente a Regressão Logística com `p-valor = 0,0039`)**, o **maior PR-AUC (`0,7450`)**, o **menor overfitting entre os ensembles (`Gap = 0,097`)** e **probabilidades naturalmente calibradas** (sem distorção por `class_weight`, beneficiando diretamente a análise de calibração e a dashboard interativa do Lúcio).

### ✔️ Etapa 12 (Mike, Entrega Final): Avaliação Final Única no Conjunto de Teste e Exportação (`modelo_final.joblib`)
- **Integridade do split confirmada:** impressão digital MD5 de `X_test` conferida (`d91d65851f73ecdf82e4d7648a2b7d4b`, `4.669` escolas, `689` *Sim* = `14,76%`). O conjunto de teste foi avaliado **uma única vez**, sem qualquer novo `fit`.
- **Resultados oficiais no Teste (`Gradient Boosting Otimizado`, limiar `0,33` escolhido na CV):**
  - **F1-Score:** **`0,6879`** (vs. `0,7052 ± 0,0161` na CV 10 folds e `0,6514` no limiar padrão `0,50` — ganho real de `+0,0365` no teste inédito!)
  - **ROC-AUC:** **`0,9438`** (vs. `0,9474 ± 0,0049` na CV — diferença de apenas `-0,0036`)
  - **PR-AUC:** **`0,7286`** (vs. `0,7450 ± 0,0168` na CV)
  - **Recall:** **`79,97%`** (`551` de `689` escolas `>= 600` encontradas; apenas `138` perdidas — contra `62,1%` no limiar `0,50`, recuperando `+123` escolas!)
  - **Precisão:** **`60,35%`** (`362` falsos positivos em `3.980` escolas `< 600`; especificidade de `90,9%`) | **Acurácia:** **`89,29%`** (`4.169` acertos totais)
- **Verificação final de Overfitting (Treino vs. CV 10 folds vs. Teste em `t = 0,33`):**
  - `F1`: Treino `0,7628` → CV `0,7052 ± 0,0161` → Teste `0,6879` (`Gap Treino - Teste = 0,075`, `Diferença CV - Teste = 0,017`, dentro de ~1 DP da CV).
  - `ROC-AUC`: Treino `0,9679` → CV `0,9474 ± 0,0049` → Teste `0,9438` (`Gap Treino - Teste = 0,024`). Generalização sólida e sem sinal de vazamento.
- **Exportação e Handoff para o Lúcio:** salvo em `modelo_final.joblib` (`~445 KB`, sem referência a cache temporário) com teste de recarregamento idêntico, além das variáveis `MODELO_FINAL_OTIMIZADO`, `LIMIAR_OTIMO`, `prob_teste`, `pred_teste` e `y_test` prontas no notebook.

---

## 🛠️ 5. Próximos Passos da Entrega Final (Parte do Lúcio e Vídeo em Grupo)

- **Artefatos finais (Lúcio — 15% + bônus 5% + 3%):**
  - **Calibração (+3% bônus):** curva de calibração e Brier Score usando `prob_teste` e `y_test` (probabilidades naturalmente calibradas sem distorção de `class_weight`).
  - **Model Card em PDF (15%):** documentação completa seguindo o framework de Model Cards (dataset, pipeline, métricas finais do teste, limitações e considerações éticas).
  - **Dashboard interativa em HTML (+5% bônus):** carregando `modelo_final.joblib` (com foco nos 13 atributos selecionados pelo RFE na Etapa 9 e limiar `0,33`).
- **Vídeo de até 5 minutos (15% — os três integrantes):** cada integrante grava ~1min30 explicando sua parte (Mike: problema, EDA, comparação estatística, otimização/limiar e resultado final no teste; Gabriel: pré-processamento, pipeline e seleção de atributos; Lúcio: model card, calibração, dashboard e edição final).
