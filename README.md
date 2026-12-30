<picture>
  <source media="(max-width: 540px)" srcset="https://raw.githubusercontent.com/Andrei-F-Inomata/Andrei-F-Inomata/main/assets/capa-mobile.png">
  <img width="100%" src="https://raw.githubusercontent.com/Andrei-F-Inomata/Andrei-F-Inomata/main/assets/capa.png" alt="Andrei Ferreira Inomata • Análise e Ciência de Dados. A curva mostra 96 horas do índice geomagnético Dst, com mínimo de −387 nT.">
</picture>

Desenvolvo projetos de **análise de negócios** e **modelagem preditiva**. Uso SQL e Power BI para entender o que pesa na margem de vendas e Python para estudar eventos raros em séries temporais.

<!--
Opcional: inclua uma frase sobre sua formação e seus interesses atuais.
Para exibir os links, preencha e mova a linha abaixo para fora deste comentário.

[LinkedIn](URL_DO_LINKEDIN) · [Currículo](URL_PUBLICA_DO_CURRICULO) · [E-mail](mailto:EMAIL_PROFISSIONAL)
-->

## Projetos em destaque

<!--
Para adicionar um projeto, copie o bloco abaixo para fora do comentário.
Use apenas links públicos. Reordene ou remova os blocos como preferir.

### [Título do projeto](URL_DO_REPOSITORIO)

Pergunta investigada, sua contribuição e um resultado verificável.

`Ferramenta` `Método` · [Ver análise](URL_DA_ANALISE)
-->

### [Previsão de tempestades geomagnéticas](https://github.com/Andrei-F-Inomata/Predicao-Eventos-Extremos)

**Como antecipar uma tempestade geomagnética?** Com a Equipe CDI, trabalhei em um modelo LSTM para prever o índice Dst a partir de dados de vento solar, posição de satélites e manchas solares.

> A curva da capa mostra o menor valor observado na série, **−387 nT**. Das **139.872 observações horárias**, apenas **729 (0,52%)** tiveram Dst igual ou inferior a −100 nT. Essa raridade é um bom motivo para avaliar os erros do modelo também durante as tempestades.

[Explorar o notebook](https://github.com/Andrei-F-Inomata/Predicao-Eventos-Extremos/blob/main/notebooks/PredicaoDST.ipynb) · [Ler o relatório da equipe](https://github.com/Andrei-F-Inomata/Predicao-Eventos-Extremos/blob/main/docs/Relatorio_Equipe_CDI.pdf)

<details>
<summary>Como cheguei a esses números com SQL</summary>

Na raiz do [projeto](https://github.com/Andrei-F-Inomata/Predicao-Eventos-Extremos), execute esta consulta no DuckDB sobre o [arquivo de observações](https://github.com/Andrei-F-Inomata/Predicao-Eventos-Extremos/blob/main/data/labels.csv).

```sql
SELECT
    COUNT(*) AS horas,
    MIN(dst) AS minimo_nt,
    COUNT(*) FILTER (WHERE dst <= -100) AS horas_intensas,
    ROUND(100 * AVG(CASE WHEN dst <= -100 THEN 1 ELSE 0 END), 2) AS percentual
FROM read_csv_auto('data/labels.csv');
```

A janela da capa começa 36 horas antes do mínimo e termina 60 horas depois, no período `train_a`. Cada linha representa uma hora. Uma mesma tempestade pode durar várias horas.

</details>

## Ferramentas que uso

| Área | Aplicação | Ferramentas |
| :--- | :--- | :--- |
| **Business Intelligence** | Modelagem dimensional, indicadores e painéis | Power BI, DAX, Power Query |
| **Preparação de dados** | Coleta, limpeza e validação de cargas | Python, SQL, PostgreSQL |
| **Ciência de dados** | Análise exploratória e previsão de séries temporais | pandas, scikit-learn, TensorFlow |

[Ver todos os repositórios públicos →](https://github.com/Andrei-F-Inomata?tab=repositories)
