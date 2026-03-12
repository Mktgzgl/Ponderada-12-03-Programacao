# Explicações curtas — ponderada VPL e TIR

## Uso da planilha oficial
A planilha oficial foi usada como fonte dos dados do projeto, especialmente da linha **Fluxo de Caixa**. Esses valores foram extraídos do arquivo `.csv`, tratados em Python e convertidos para uma lista de fluxos utilizada nos cálculos financeiros.

## Comparação entre planilha e Python
A planilha facilita a visualização e o uso de fórmulas prontas, enquanto o Python exige programação da lógica, mas oferece mais transparência, reutilização e automação. Os dois formatos seguem os mesmos conceitos financeiros, mas são implementados de maneiras diferentes.

## VPL
O VPL mede quanto valor o projeto gera hoje ao descontar os fluxos futuros por uma taxa mínima de atratividade. Na planilha, esse cálculo é feito por uma função pronta. Em Python, ele foi implementado manualmente, trazendo cada fluxo a valor presente e somando todos os resultados.

## TIR
A TIR representa a taxa que faz o VPL do projeto ser igual a zero. Na planilha, ela é obtida por uma função interna da ferramenta. Em Python, foi calculada com o método de Newton-Raphson, mostrando de forma explícita a lógica de aproximação usada para encontrar essa taxa.

## Payback
O payback indica em quanto tempo o investimento retorna. Em Python, foram feitas funções para o payback simples e o payback descontado. Na planilha, esse cálculo normalmente exigiria fórmulas auxiliares e somas acumuladas.

## Tratamento dos dados
Na planilha, os valores já aparecem organizados visualmente. Em Python, foi necessário ler o `.csv`, localizar a linha correta de **Fluxo de Caixa**, selecionar as colunas dos anos e converter os números para formato numérico.

## Conclusão
A comparação mostrou que o Python reproduz os conceitos aplicados na planilha, mas com maior detalhamento sobre a lógica dos cálculos. Isso torna a análise mais automatizada e mais fácil de reproduzir em outros cenários.
