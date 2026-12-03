# Análise de vibração de drones com hélices saudáveis e defeituosas

Código da análise dos sinais, da extração de características e da classificação do projeto de CIN0020 Sinais e Sistemas (Grupo 11: Carolina Santiago de Medeiros, Karolyne Bezerra Rocha e Milla Rwana de Araújo Silva). Os relatórios estão na raiz do repositório: [`../relatorio_entrega1.pdf`](../relatorio_entrega1.pdf), com a caracterização dos sinais no tempo e na frequência, e [`../relatorio_entrega2.pdf`](../relatorio_entrega2.pdf), com a classificação e as conclusões do projeto.

## Conteúdo da pasta

```
main.ipynb                     notebook com todo o pipeline e os textos explicativos
caracteristicas_janelas.csv    tabela de características, uma linha por janela de 1 s
output/
  figuras/                     as oito figuras usadas no relatório
  tabelas/                     tabelas auxiliares (registros, resumos, separação d, correlações, rotação, métricas dos modelos)
README.md                      este arquivo
```

O `main.ipynb` vai da leitura dos registros até a extração e a análise das características: seleção e verificação dos dados, janelamento, análise no tempo, FFT e características espectrais, resolução espectral, aliasing, comparação entre domínios, investigação adicional e classificação saudável ou defeito com Random Forest, em três modelos (características temporais, espectrais e combinadas) avaliados por validação cruzada por registro. O notebook já está salvo com as saídas da última execução, e a tabela `caracteristicas_janelas.csv` e todo o conteúdo de `output/` são gerados por ele.

A tabela de características tem uma linha por janela de 1 s (2.160 janelas), com o identificador do registro de origem (`id`), o índice e o instante inicial da janela, a classe (`saudável` ou `defeito`), o tipo de falha, a severidade, a velocidade e as 15 características (7 temporais e 8 espectrais).

## Como obter os dados

O dataset é o DronePropB (Mendeley Data, DOI [10.17632/xkvfjmm8zg.1](https://doi.org/10.17632/xkvfjmm8zg.1)), com cerca de 550 MB, e não faz parte do repositório.

1. Na página do dataset, use *Download All* e descompacte o arquivo.
2. Copie a pasta `DronePropB Ground Testing Dataset`, a que contém os 111 arquivos `.mat`, para esta pasta, ao lado do `main.ipynb`.

Arquivos usados na análise: a configuração C1 nas velocidades SP1 a SP3, com os 9 registros saudáveis `F0_SV0_SP{1,2,3}_C1_R{1,2,3}.mat` e os 27 com defeito `F{1,2,3}_SV{1,2,3}_SP{1,2,3}_C1.mat`. Os registros equivalentes da configuração C2 são usados só na verificação dos dados e na checagem da seção 5.

## Como executar

Com Python 3.10 ou mais recente, instale as dependências e abra o notebook a partir desta pasta:

```
python -m pip install numpy pandas matplotlib scipy scikit-learn notebook
jupyter notebook main.ipynb
```

No Jupyter, execute todas as células (*Run All*). A execução completa leva cerca de um minuto e gera `caracteristicas_janelas.csv` e as pastas `output/figuras/` e `output/tabelas/`. O notebook foi testado com Python 3.11, numpy 1.24, pandas 1.5, matplotlib 3.7, scipy 1.10 e scikit-learn 1.2. Os modelos usam semente fixa, então os resultados se repetem a cada execução. Com versões mais novas (testado com scikit-learn 1.7, numpy 2.2 e pandas 2.3), as métricas mudam no máximo em uma janela, sem alterar nenhum valor arredondado.
