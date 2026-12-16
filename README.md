# Desafio 03 – O Mistério do Festival Ilha do Som

Análise de Ciência de Dados do desempenho operacional de bares e praça de alimentação do festival Ilha do Som (São Luís, 14 e 15/11/2026).

## Squad
| Integrante | Trilha |
|---|---|
| Felipe Ferreira Gomes | Ciência de Dados |
| Sara Cristina Campos da Silva | Ciência de Dados |
| Bárbara Kamila Fontenele Pereira | Ciência de Dados |
| Matheus Victor de Assis Costa | Automação e AI |

## Ferramenta usada
Python (Pandas, Matplotlib e Seaborn). O notebook executado está em [`analise/analise.ipynb`](analise/analise.ipynb); a planilha completa (com fórmulas, Cruzamento, Resumo e mapas) está em [`analise/planilha_squad.xlsx`](analise/planilha_squad.xlsx).

## Planilha do squad
A [planilha de análise do squad](analise/planilha_squad.xlsx) reúne os cálculos, o cruzamento por setor e faixa horária, o resumo e os mapas. A planilha de coleta do Google Sheets está vinculada no documento de comprovação enviado pela plataforma do desafio.

O notebook lê [`dados/relatos.csv`](dados/relatos.csv), publicado no repositório em 15/12/2026. Em 16/12/2026, a coleta individual no Make gravou os mesmos 49 relatos no Google Sheets. A conferência comparou, campo a campo, ID, autor, data e hora, estrelas, local, categoria e comentário.

## Como fizemos
1. **Tratamento das vendas**: remoção de linhas repetidas (134 → 128), padronização de setores (`bar central`, `Bar Principal`, `Praca de Alimentacao`) e de faixas (`20:00-22:00` → `20h - 22h`), `NÃO/SIM` → `Não/Sim`, e conversão de `R$ 710,78` para número. Conferência: 4 setores, 4 faixas, soma **R$ 225.993,47**, **339** transações recusadas.
2. **Preparação dos relatos**: criação de `faixa_horaria` a partir de `data_hora` e filtro dos relatos de problema (Fila, Estoque, Pagamento) dos 4 pontos de venda: 49 relatos, **39** de problema.
3. **Cruzamento**: resumo das duas bases por setor + faixa horária e `merge` (16 linhas; Bar Central 16h - 18h = R$ 5.665,44) e variação das vendas contra a faixa anterior do mesmo local.
4. **Mapas de calor** de vendas e de relatos e aplicação do roteiro "Do mapa ao ponto crítico".

## Mapas de calor
![Mapa de vendas](imagens/mapa_vendas.png)
![Mapa de relatos](imagens/mapa_relatos.png)

## Respostas às 3 perguntas
**1. Em qual horário e setor houve mais reclamação?**
Na **Praça de Alimentação, 20h - 22h: 10 relatos de problema** (dos 39). A faixa 20h - 22h concentra 22 dos 39 relatos (56%); o setor com mais relatos no total é o Bar Central (12).

**2. Qual foi o principal motivo das reclamações em cada local?**

| Local | Fila | Estoque | Pagamento | Principal motivo |
|---|---|---|---|---|
| Bar Central | 5 | 4 | 3 | **Fila** |
| Bar Lagoa | 3 | 1 | 3 | **Fila e Pagamento (empate, 3 cada)** |
| Bar Palco Principal | 3 | 2 | 4 | **Pagamento** |
| Praça de Alimentação | 3 | 5 | 3 | **Estoque** |

No festival inteiro: Fila 14, Pagamento 13, Estoque 12. Fila foi a queixa mais frequente no festival. Na faixa crítica da Praça de Alimentação, a falta de estoque foi a queixa mais frequente e coincidiu com ruptura nos oito intervalos observados.

**3. Onde e quando as reclamações coincidem com queda nas vendas?**
**Praça de Alimentação, 20h - 22h**: vendas de R$ 33.803,26 (18h - 20h) para R$ 27.538,66, **-18,5%**. Nessa faixa o estoque ficou zerado em **8 de 8** meias-horas, e às 21h, nos dois dias, houve **26 e 25 transações recusadas** (média de 12 por faixa nas outras faixas da praça), com vendas de R$ 789 e R$ 1.276 contra ~R$ 4.246 de média nas outras meias-horas. Os outros quadros mais fortes (Bar Palco Principal 20h - 22h, Bar Lagoa 20h - 22h) tiveram vendas em alta (+67% e +92%) e foram descartados pelo roteiro. O Bar Central 22h - 00h (-34%, 5 relatos) é o segundo candidato, mas com metade dos relatos.

A ruptura de estoque é a hipótese mais sustentada para a queda de vendas nesse ponto. Os dados de venda e feedback não permitem quantificar o prejuízo contábil nem atribuir um valor perdido a cada fator.

## Resumo (contrato de saída)
| Campo | Valor |
|---|---|
| ponto_critico | Praça de Alimentação, 20h - 22h |
| principal_motivo | Estoque |
| qtd_relatos_ponto_critico | 10 |
| variacao_vendas | -18,5% |
| recomendacoes | ver abaixo |

## Recomendações para a diretoria
1. **Garantir reposição de estoque na Praça de Alimentação entre 20h e 22h:** reposição programada às 19h e às 20h30 dos itens mais vendidos (arroz de cuxá, torta de camarão, peixe frito, caranguejo). O estoque zerou em todas as meias-horas dessa faixa e Estoque é o principal motivo (4 dos 10 relatos).
2. **Ter contingência de pagamento no horário do show principal (20h - 22h):** maquininhas e rede de reserva, modo offline e confirmação de Pix. Às 21h as recusas chegaram a 26 e 25 por meia hora e as vendas caíram de ~R$ 4.000 para R$ 789 e R$ 1.276.
3. **Reforçar caixas e atendentes e separar a fila de compra da de retirada:** Fila é a causa mais citada no Bar Central (5 relatos) e a faixa 20h - 22h concentra 22 dos 39 relatos; na Praça, a queda foi de -18,5% frente à faixa anterior.

## Bônus
- Média de estrelas (problemas) mais baixa: Bar Lagoa 22h - 00h (1,0) e Bar Palco Principal 22h - 00h (1,33); 20h - 22h fica entre 1,5 e 1,67.
- Nenhum autor aparece em mais de um relato: as reclamações não estão concentradas em poucas pessoas.
- Correlação relatos × transações recusadas: **0,74**; relatos × variação das vendas: -0,35 (faixas com faixa anterior).
- Gráfico da noite: ![Vendas por horário](imagens/grafico_noite_vendas.png)

## Estrutura
```
dados/    vendas_original.csv, relatos.csv, vendas_tratada.csv (+ cruzamento.csv, resumo.csv)
analise/  analise.ipynb (executado), requirements.txt, planilha_squad.xlsx
imagens/  mapa_vendas.png, mapa_relatos.png, grafico_noite_vendas.png
```
