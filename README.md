<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-escuro.svg">
  <img src="assets/banner-claro.svg" alt="Wesley Luiz, analista de dados. Oracle SQL, Winthor, Power BI e Grafana." width="100%">
</picture>

Escrevo as consultas que transformam o ERP em resposta: quem compra mais, o que parou de vender e o que há de fato em estoque. Hoje faço isso na **Comal Comércio**, em Recife, e curso Análise e Desenvolvimento de Sistemas na UNIFAFIRE.

**[Ver portfólio](https://portifolio-silk-eta-42.vercel.app)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/wesley-luiz-7a791b24b/)** &nbsp;·&nbsp; Aberto a vagas em análise de dados e banco de dados

## Como eu penso um relatório

**Pergunta:** quais poucos clientes concentram a maior parte do faturamento?

```sql
WITH vendas_cliente AS (
  SELECT cliente, SUM(valor) AS total
  FROM vendas
  GROUP BY cliente
), acumulado AS (
  SELECT cliente, total,
         100.0 * SUM(total) OVER (ORDER BY total DESC, cliente ROWS UNBOUNDED PRECEDING)
               / SUM(total) OVER () AS pct
  FROM vendas_cliente
)
SELECT cliente, total,
       CASE WHEN pct <= 80 THEN 'A' WHEN pct <= 95 THEN 'B' ELSE 'C' END AS classe
FROM acumulado
ORDER BY total DESC;
```

[Teste esta Curva ABC no portfólio](https://portifolio-silk-eta-42.vercel.app), com dados fictícios.

## Projetos

| | |
|---|---|
| **[Painel de vendas](https://github.com/wesley-luiz03/gostosao)** | Lê planilhas CSV e mostra as vendas por dia, semana, mês e ano.<br>`Node.js` `Express` |
| **[Recadastro de membros](https://github.com/wesley-luiz03/Forms2iba)** | Substitui a digitação manual de cerca de 500 cadastros e exporta em XLSX, SQL e PDF.<br>`Next.js` `TypeScript` `PostgreSQL` |
| **[SinalAberto](https://github.com/wesley-luiz03/sinalAberto)** | Mapa em tempo real dos semáforos com problema em Recife.<br>`Next.js` `Supabase` `Leaflet` |
| **[Automação de escala](https://github.com/wesley-luiz03/Automacao-Escala-iGreja)** | Monta a escala de voluntários a partir de uma planilha.<br>`Google Apps Script` |
| **[Site da 2IBA](https://github.com/wesley-luiz03/2ibaweb)** | Agenda, boletim, galeria e transmissões da igreja.<br>`Next.js` `Tailwind CSS` |

## Ferramentas

**Dados** &nbsp; Oracle SQL, PostgreSQL, Power BI, Grafana, Excel, Python<br>
**Web** &nbsp; TypeScript, Next.js, React, Supabase<br>
**Rotina** &nbsp; Winthor (TOTVS), Git, Docker
