# Porsche Sales Analytics

Dashboard interativo para análise de desempenho de vendas automotivas, desenvolvido como projeto de portfólio com foco em análise de dados e visualização de informações.

**Acesse o dashboard publicado:**  
https://gabrielaanalisededados-debug.github.io/porsche-sales-analytics/

## Sobre o projeto

O Porsche Sales Analytics transforma uma base educacional de vendas sanitizada em um painel interativo. O objetivo é explorar o faturamento, comparar o desempenho dos modelos e dos estados e entender a distribuição das formas de pagamento.

O dashboard foi desenvolvido em um único arquivo HTML, com CSS e JavaScript incorporados. Os dados utilizados também estão incorporados ao próprio arquivo, permitindo abrir o painel diretamente no navegador, sem instalar dependências.

## Perguntas de negócio

O projeto foi estruturado para responder a três perguntas:

1. **Quais modelos Porsche geram maior faturamento?**  
   Ranking dos 10 modelos com maior soma dos preços de venda.

2. **Quais estados concentram maior volume de vendas e faturamento?**  
   Ranking dos estados, exibindo faturamento e quantidade de vendas.

3. **Quais formas de pagamento são mais utilizadas?**  
   Distribuição da quantidade de vendas e participação percentual por forma de pagamento.

## Indicadores e filtros

### Indicadores (KPIs)

- Quantidade de vendas analisadas.
- Faturamento total.
- Ticket médio.
- Quilometragem média registrada.

### Filtros interativos

- Modelo.
- Estado.
- Ano-modelo.
- Forma de pagamento.

Os indicadores e gráficos são recalculados conforme os filtros selecionados. Também há uma opção para limpar todos os filtros.

## Dados e tratamento

A análise utiliza uma base educacional com **100 registros de vendas** e campos sanitizados. A preparação foi realizada no Excel antes da incorporação dos dados ao dashboard.

Etapas e verificações realizadas:

- Seleção dos campos sanitizados para compor a base de análise.
- Conversão dos campos de ano-modelo, preço de venda e quilometragem para valores numéricos.
- Verificação de 100 registros e 100 identificadores de venda únicos.
- Verificação de preenchimento das 10 colunas da base.
- Identificação de 24 registros com data marcada como `INVALID`.
- Preservação dos registros com data inválida, sem excluir vendas da base.

As datas `INVALID` foram mantidas. Como o escopo deste painel não inclui análise temporal, esses registros não impedem as análises por modelo, estado e forma de pagamento.

### Escopo e qualidade da base

| Característica | Quantidade |
|---|---:|
| Registros de venda | 100 |
| Identificadores únicos | 100 |
| Modelos distintos | 40 |
| Estados distintos | 33 |
| Formas de pagamento | 9 |
| Status de entrega | 10 |
| Datas inválidas identificadas | 24 |

Os valores monetários são apresentados em **dólares americanos (US$)**. A unidade da quilometragem não foi especificada no painel, pois não foi confirmada na documentação da fonte.

## Tecnologias utilizadas

- **HTML5** — estrutura do dashboard.
- **CSS3** — identidade visual, layout e responsividade.
- **JavaScript** — filtros, cálculos e atualização dinâmica dos gráficos.
- **Microsoft Excel** — preparação, conversão e validação da base.
- **GitHub** — versionamento e hospedagem do código.
- **GitHub Pages** — publicação do dashboard.

## Identidade visual

O painel utiliza uma identidade visual inspirada no posicionamento premium do setor automotivo, com fundo escuro, tons de grafite, tipografia clara e detalhes dourados.

O layout é responsivo e foi testado em uma janela de visualização estreita, com os gráficos organizados em uma única coluna.

## Como executar localmente

1. Faça o download ou clone este repositório.
2. Abra o arquivo `index.html` em um navegador atualizado.
3. Utilize os filtros para explorar os dados.

Não é necessário instalar bibliotecas ou executar um servidor local.

## Uso de inteligência artificial

O ChatGPT foi utilizado como apoio durante o desenvolvimento para:

- Estruturar as etapas do projeto e as perguntas de negócio.
- Orientar o processo de preparação e validação dos dados.
- Apoiar a construção e os ajustes do HTML, CSS e JavaScript.
- Revisar os cálculos, filtros e comportamento responsivo.

As decisões de escopo, conferências dos dados, testes no navegador, organização do repositório e publicação foram acompanhadas e validadas durante o desenvolvimento.

## Observações

- A base utilizada é educacional e contém campos sanitizados.
- O dashboard apresenta análises descritivas da amostra disponibilizada; não representa necessariamente o desempenho real ou oficial da Porsche.
- Os 24 registros com data `INVALID` foram preservados e não foram utilizados para análises temporais.

## Autoria

Projeto desenvolvido por **Gabriela Bittencourt** como parte do portfólio de Análise de Dados.

**Dashboard:** https://gabrielaanalisededados-debug.github.io/porsche-sales-analytics/  
**Repositório:** https://github.com/gabrielaanalisededados-debug/porsche-sales-analytics
