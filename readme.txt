# 📊 Folha de Pagamento - Análise com Python

Este projeto foi desenvolvido para calcular e analisar a folha de pagamento de uma empresa, utilizando Python e Jupyter Notebook. Ele considera salário base, faltas e horas extras de cada funcionário, gerando o salário líquido e visualizações gráficas.

## 🚀 Funcionalidades

- Cadastro de funcionários com salário base, faltas e horas extras
- Cálculo do salário líquido com base em regras de desconto e adicional
- Identificação de funcionários com salário acima da média
- Detecção de quem teve mais faltas
- Geração de gráfico de barras com os salários líquidos

## 🧮 Fórmulas utilizadas

- **Desconto por falta**: R$ 50,00 por dia
- **Adicional por hora extra**: R$ 20,00 por hora
- **Salário líquido** = salário base − (faltas × desconto) + (horas extras × adicional)

## 📈 Visualização

O projeto utiliza `matplotlib` para gerar um gráfico de barras com os salários líquidos de todos os funcionários, facilitando a análise visual.

## 🛠️ Como rodar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/nome-do-repo.git
