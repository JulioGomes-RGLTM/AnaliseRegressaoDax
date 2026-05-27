Essa documentação é voltada para a aplicação da análise de regressão no Power BI com a linguaguem DAX, sem auxílio de ferramentas externas. O uso é ideal para análise conjunta com indicadores operacionais e gerenciais.

NOTAS DO AUTOR-------------------------------------------------------------------------------------------------
Essa documentação surgiu da necessidade de trazer elementos estatísticos para o Power BI, que são tão comuns em progrmas dedicados, como minitab. A centralidade de informações tem seus pontos positivos se tratando de acessibilidade, comunicação e integração, porém tem os pontos negativos referentes a limitações da ferramenta, dificuldade de desenvolvimento e tempo de execução.
---------------------------------------------------------------------------------------------------------------
Análise de regressão é uma ferramenta estatística que define a reta que melhor descreve um comportamento entre 2 variáveis, podendo predizer futuras ocorrências e destacar ocorrências problemáticas caso as variáveis estejam correlacionadas. A análise de regressão somente pode ser feita com ambas variáveis sendo numéricas (Não categóricas, datas ou booleanas). Quanto maior o tamanho do banco de dados, melhor é a análise.

1º Passo: Verifique o tamanho do banco de dados (Recomendado mínimo: 100 registros)
2º Passo: Verifique as categorias das variáveis a serem analisadas
3º Passo: Identifique quais serão as variáveis X e Y (Teóricamente, X influência Y)
4º Passo: Crie medidas de médias de X e Y (usar allselect para evitar erros de desenho de gráficos)
5º Passo: Crie as medidas correlação, p-valor-r e r2

r2 mede o quanto de Y é explicado por X. Recomendado mínimo: 0,7.
correlação mede a força (0 a 1) e direção (Positivo ou Negativo) da influência de X em Y.
p-valor-r define se a correlação é um fato ou acaso. Recomendável máximo: 0,05.
Em caso de correlação não factível, demais análises são desnecessárias.

6º Passo: Crie a tabela normal e a medida equacao-regressao

A partir desse ponto, a análise já está feita e pode ser usada como referência para a predição alterando o SELECTEDVALUE(Tabela[X]) para um parâmetro, por exemplo. Recomendável visualização: Gráfico de linha


PASSOS OPCIONAIS RECOMENDADOS
7º Passo: Crie as medidas limite-grafico (Superior e Inferior)

É importante ressaltar que as faixas de limite utilizam o conceito de precisão:
-> 99% de precisão - registros até 3 * desvio padrão
-> 95% de precisão - registros até 2 * desvio padrão
-> 67% de precisão - registros até 1 * desvio padrão
Registros cujo valor seja além das faixas serão considerados erros ou falhas. Precisão recomendada: 95%.
O cálculo dessas medidas podem ser substituídas por alguma definição imposta ao processo, como regulamentações ou decisões de diretoria.

8º Passo: Crie a medida cor-faixas.
9º Passo: Desenhe um gráfico de dispersão com as variáveis (Sem resumir) e personalize as cores dos pontos com o valor do campo, selecionando a medida cor-faixa.


MEDIDAS ADICIONAIS
desvio-padrao: Mede a dispersão de uma variável em relação a sua média.
limite-normal: Define as faixas de limites levando em consideração somente Y, para efeitos dispersão da média.
curva-normal: Desenha a distribuição normal da variável (estático).
teste-t: Calcula a diferença entre as médias de 2 distribuições (também pode ser usado com desvio padrão e outros)
p-valor-t-igualdade: Verifica se o teste t é uma igualdade, podendo ser um indicativo que as 2 distrubuições são iguais.
p-valor-t-unicaudal: Verifica se o teste t tem direção.
-> NORM.S.DIST para Y<X (Média da distruição normal à esquerda)
-> 1 - NORM.S.DIST para Y>X (Média da distruição normal à direita)

Todos os cálculos de p-valor seguem a mesma regra dos 0,05. Caso o p-valor seja menor ou igual a 0,05 a hipótese nula (ausência de efeito) é rejeitada com 95% de certeza, ou seja, a hipótese testada é a mais plausível.

