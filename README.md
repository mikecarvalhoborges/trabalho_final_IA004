# IA004 — Trabalho Prático (Entrega Parcial): Conhecer os Dados (EDA Completa)

Repositório do Trabalho Prático da disciplina **IA004 — Aprendizado de Máquina Supervisionado** (Especialização em IA Avançada · UFRGS · 2026/2).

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

- `IA004_Entrega_Parcial_EDA_Mike.ipynb`: Notebook principal contendo as **4 Etapas completas da EDA (Conhecer os Dados — 35% da nota da Entrega Parcial)**, já executado, com colunas renomeadas para nomes legíveis (sem *underscore*) e explicações didáticas diretas voltadas para a avaliação da professora.
- `Bases de dados/bases_de_dados/base_escolas_enem_censo_2025_23343.csv.gz` (**2,53 MB**): Base analítica oficial compactada (`23.343` escolas x `310` colunas originais), carregada automaticamente via link *Raw* do GitHub no notebook.
- `Bases de dados/bases_de_dados/base_escolas_enem_censo_2025_23343.csv` (**17,53 MB**): Mesma base de 310 colunas em CSV aberto.
- `Bases de dados/bases_de_dados/base_painel_escolas_23343.csv` (**4,21 MB**): Base enxuta apenas com as **32 colunas** selecionadas no DataFrame `df` já renomeadas com nomes legíveis sem *underscore*.
- `requirements.txt`: Lista de pacotes utilizados (`numpy`, `pandas`, `scipy`, `matplotlib`, `seaborn`, `scikit-learn`, `inflate64`).

---

## 📋 3. Tabela de Mapeamento das 32 Colunas do DataFrame `df` (Sem Underscore)

| Nome Legível em `df` (Sem Underscore) | Código Original INEP | Papel no Modelo | Valores Faltantes (`NaN`) | Resultado do Teste Estatístico (Etapa 4) |
| :--- | :--- | :--- | :---: | :--- |
| `Codigo da Escola` | `CO_ENTIDADE` | Identificador (remover do `X`) | 0 (0,00%) | — |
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

## ✅ 4. Resumo das 4 Etapas Concluídas (Mike / Mark — EDA Completa)

### ✔️ Etapa 1 (1º Bullet Point): Visão Geral dos Dados
- União entre `CO_ESCOLA` (ENEM 2025) e `CO_ENTIDADE` (Censo Escolar 2025) resultando nas **`23.343` escolas** da base analítica oficial.
- Dicionário das 32 colunas renomeadas sem *underscore*, diagnóstico dos valores faltantes estruturais (*MNAR*) e distribuição das classes (`14,76%` *Sim* vs. `85,24%` *Não*).
- Explicação didática de **Paradoxo da Acurácia**, **F1-Score**, **ROC-AUC**, **PR-AUC**, **`stratify=y`**, **`StratifiedKFold`** e **MNAR**.

### ✔️ Etapa 2 (2º Bullet Point): Gráficos de Cada Coluna Sozinha (Análise Univariada)
- Gráficos univariados das **15 colunas categóricas** e **11 colunas numéricas**, cada uma acompanhada de **1 frase síntese**.
- Demonstração da forte assimetria positiva (`Skewness` entre `2,3` e `87,9`) de todas as variáveis numéricas, justificando o uso de mediana, **Mann-Whitney U** e **`RobustScaler`**.

### ✔️ Etapa 3 (3º Bullet Point): Gráficos de Cada Coluna Contra a Resposta (Análise Bivariada)
- Gráficos da **taxa percentual de escolas `"Sim (>= 600)"`** para as 15 colunas categóricas contra a linha de base nacional (`14,76%`).
- *Boxplots* sem *fliers* extremos comparando os quartis de **`Não (< 600)`** vs. **`Sim (>= 600)`** para as 11 colunas numéricas.

### ✔️ Etapa 4 (4º Bullet Point): Dois Testes Estatísticos Prontos (Qui-Quadrado e Mann-Whitney U)
- **Teste Qui-Quadrado + V de Cramér (15 categóricas):** Comprovou que **13 de 15 variáveis** possuem associação estatisticamente real (`p-valor < 0,001`), enquanto **`Agua Potavel` (`p-valor = 0,880`)** e **`Internet para Alunos` (`p-valor = 0,168`)** não têm diferença estatística (as pequenas diferenças vistas no gráfico são fruto de sorte/ruído).
- **Teste U de Mann-Whitney + Tamanho do Efeito (11 numéricas):** Comprovou que **10 de 11 variáveis** possuem diferença real (`p-valor < 0,01`), destacando maiores valores no grupo *Sim* para `Salas Utilizadas` (`Efeito = +0,476`) e `Salas Climatizadas` (`Efeito = +0,377`), e menores valores no grupo *Sim* para `Turmas Ensino Medio` (`Efeito = -0,461`), `Razao Aluno por Docente EM` (`Efeito = -0,436`) e `Matriculas Ensino Medio` (`Efeito = -0,380`). Apenas **`Computadores de Mesa Alunos` (`p-valor = 0,360`)** deu diferença por sorte/ruído.
- Inclui gráfico horizontal de **Ranking de Força e Direção dos Atributos**.

---

## 🛠️ 5. Guia de Handoff Pronto para o Colega (Próxima Seção: Pré-Processamento)

Para continuar o trabalho no notebook a partir da próxima seção (**Pré-Processamento**), todas as variáveis já estão carregadas em `df` e todas as decisões exigidas pela professora já estão justificadas na seção `4.1`:

1. **Separar `X` e `y` (removendo identificadores e variáveis derivadas do ENEM para evitar *Data Leakage*):**
   ```python
   COLUNAS_REMOVER = [
       "Codigo da Escola", "Nome da Escola",
       "Alunos Participantes ENEM", "Media Geral ENEM",
       "Alvo Media 600 Binario", "Alvo Media 600"
   ]
   X = df.drop(columns=COLUNAS_REMOVER).copy()
   y = df["Alvo Media 600 Binario"].copy()
   ```
2. **Opcional (Justificado pela Etapa 4):** Vocês podem testar a remoção das 3 colunas que deram **"Sorte / Ruído (`p-valor > 0,05`)"** nos testes estatísticos (`"Agua Potavel"`, `"Internet para Alunos"`, `"Computadores de Mesa Alunos"`).
3. **Split Treino/Teste Estratificado ANTES de qualquer `.fit()` (Regra anti-leakage):**
   ```python
   from sklearn.model_selection import train_test_split
   X_train, X_test, y_train, y_test = train_test_split(
       X, y, test_size=0.20, random_state=SEED, stratify=y
   )
   ```
4. **Regras de Transformação (ajustadas apenas no treino, aplicadas com `.transform()` na validação/teste):**
   - **Imputação (`NaN` estruturais — Etapa 1):**
     - `Internet Banda Larga`: preencher `NaN` com `0` (são as 162 escolas onde `Acesso a Internet == 0`).
     - `Categoria Escola Privada`: preencher `NaN` com `0` (ou `"Publica"`, pois são as 16.859 escolas públicas).
   - **Encoding Categórico:** `OneHotEncoder(drop="first", handle_unknown="ignore")` nas colunas categóricas nominais (`Regiao Geografica`, `Estado UF`, `Rede Administrativa`, `Categoria Escola Privada`).
   - **Escalonamento Numérico (Etapa 2):** `RobustScaler()` nas colunas numéricas (devido à alta assimetria `Skewness > 2,3` e *outliers*).
