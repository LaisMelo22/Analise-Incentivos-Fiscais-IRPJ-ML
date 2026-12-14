# Análise Exploratória, Clusterização (K-Means + PCA) e Projeção de Incentivos Fiscais (IRPJ)

Estudo analítico e preditivo sobre o comportamento das deduções incentivadas do Imposto de Renda Pessoa Jurídica (**IRPJ**) no Brasil — abrangendo mecanismos como **Pronac (Lei Rouanet)**, **Incentivo ao Desporto**, **Fundos da Criança/Adolescente e do Idoso**, **Pronon**, **Pronas/PCD** e **Atividade Audiovisual**.

---

## Etapas da Análise & Resultados

### 1. Estruturação e Padronização dos Dados
Consolidação dos recortes nacional, estadual, setorial e por mecanismo de incentivo (série histórica 2015–2025), tratando valores nulos e métricas de potencial fiscal (`empresas_lucro_real`, `empresas_doadoras`, `deduzido_irpj_reais` e `espaco_estimado_reais`).

![Amostra do Dataset](imagens/01_dataset_incentivos.png)

### 2. Análise Comparativa: Adesão Proporcional vs. Volume Financeiro
Avaliação do comportamento estadual cruzando volume absoluto deduzido (R$ milhões) com a taxa de conversão de empresas elegíveis do Lucro Real:
* **Volume Absoluto:** Liderança concentrada em **São Paulo** (~R$ 2,74 bi) e **Rio de Janeiro** (~R$ 1,48 bi).
* **Taxa de Adesão:** **Santa Catarina** (>60%) e **Rio Grande do Sul** (~48%) apresentam a maior proporção de empresas ativas nas deduções.

![Top 10 Estados - Adesão e Volume](imagens/02_adesao_vs_volume.png)

### 3. Segmentação Não Supervisionada (`K-Means` + `PCA`)
Aplicação de **PCA (Principal Component Analysis)** retendo **81,0% da variância total** (PC1: 56,5% | PC2: 24,5%) combinada ao algoritmo **K-Means ($K=2$)** para identificar perfis estruturais entre estados e setores econômicos:
* **Cluster 0:** Polo de alta concentração e porte (SP, RJ e setores como *Eletricidade e gás*, *Financeiras e seguros*, *Indústrias extrativas*, *Água/esgoto* e *Transporte*).
* **Cluster 1:** Demais unidades federativas e setores de distribuição pulverizada.

![Segmentação via K-Means e PCA](imagens/03_cluster_kmeans_pca.png)

### 4. Modelagem de Tendência e Projeção (2015–2027)
Comparação entre ajuste **Linear** e **Polinomial (Grau 2)** sobre a série histórica de deduções realizadas (2015–2025) para estimar a trajetória de 2026–2027, capturando a inflexão de crescimento observada após 2020.

![Evolução e Projeção 2015-2027](imagens/04_projecao_deducoes.png)

---

## Tecnologias Utilizadas
`Python 3` • `Pandas` • `NumPy` • `Scikit-learn (KMeans, PCA, StandardScaler)` • `Matplotlib` • `Seaborn` • `Google Colab`
