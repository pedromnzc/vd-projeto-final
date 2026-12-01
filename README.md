# UrbanStyle · Projeto Final de Visualização de Dados

Dashboards **Executivo** e **Analítico** em Power BI, feitos com os dados de vendas e marketing da UrbanStyle (jan/2025 a out/2026).

## Estrutura

| Pasta / arquivo | Conteúdo |
|---|---|
| `dashboard/us_dashboard.pbix` | Relatório do Power BI (as duas páginas e o modelo de dados) |
| `data/urbanstyle_moda_10000_registros.csv` | Base original: 10.000 registros, separador `;` |
| `design/` | Artes de fundo das páginas (`dashboard_executivo.png`, `dashboard_analitico.png`) |
| `documents/` | Enunciados das Etapas 1, 2 e 3 |
| `outputs/UrbanStyle_Resumo_Dashboards.pdf` | Resumo para a apresentação: justificativas, insights e roteiro |
| `PLANEJAMENTO_DASHBOARD.md` | Planejamento inicial (algumas escolhas mudaram depois; o PDF é a versão final) |

## Como abrir
1. Instale o **Power BI Desktop**.
2. Abra `dashboard/us_dashboard.pbix`.

## Se mudar a pasta de lugar
As consultas leem o CSV pelo caminho completo (`C:\Users\Muniz\Documents\vd-projeto-final\data\...`). Se a pasta for movida ou o arquivo for aberto em outro computador:

1. **Página Inicial → Transformar dados → Configurações da fonte de dados**.
2. Selecione o CSV → **Alterar Origem** → aponte para o novo caminho do arquivo.
3. **Fechar e aplicar**. A mudança vale para todas as consultas de uma vez.

## Modelo de dados
- **Fato:** `f_vendas`, com uma linha por registro e as métricas em R$ e em quantidades.
- **Dimensões:** `d_calendario`, `d_regiao`, `d_produto`, `d_marketing`, `d_influenciador`, `d_dispositivo`, `d_faixa_etaria` e `d_formato_anuncio`.
- **Relações:** cada dimensão filtra a fato (1 → muitos), pelas colunas de texto. O calendário se liga pela data.

## Cuidados ao editar
- **Decimais:** o CSV usa ponto como separador decimal. Na fato, o passo do Power Query troca `.` por `,` antes de aplicar o tipo, o que só funciona num Windows em português. Para conferir se os dados estão certos, a receita líquida total deve dar **R$ 9.284.133,59**.
- **Taxas:** não use colunas de taxa como `ROAS`, `CTR_Pct` ou `Margem_Contribuicao_Pct` nos visuais, porque somadas ou em média elas dão números errados. Use a medida `ROAS_CORRETO` ou crie uma medida com `DIVIDE(...)`.
- **Campos dos visuais:** use os campos das dimensões (`d_produto[categoria]`, `d_marketing[canal_marketing]`…). As cópias que ficaram na `f_vendas` não filtram as outras tabelas.
- **Trocar a arte de fundo:** edite o PNG em `design/` e aplique em **Formatar página → Plano de fundo da tela → Imagem**, com a página em 1920 × 1080 e o ajuste em "Ajustar".
- **Cores:** lima `#C5FF2E` = logotipo e KPIs, amarelo `#FFD60A` = valores dos KPIs, roxo `#B44BFF` = molduras dos gráficos, rosa `#FF3DA8` = séries de dados, `#9484B1` = textos de apoio. A fonte é Segoe UI.
