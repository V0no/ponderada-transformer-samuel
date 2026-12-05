# Ponderada: um Transformer para o abM

**Nome:** Samuel Vono Godoi Chiovato  
**Matrícula:** A2025.1A.0274

Implementação de um Transformer para identificar o símbolo que aparece `gap` posições antes do marcador
`M` em uma sequência. Os experimentos investigam o papel da codificação posicional, os mapas de atenção,
a resposta a trocas de símbolos e o desempenho em comparação com RNN e LSTM.

## Instalação

Crie um ambiente virtual e instale as dependências:

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Testes

```sh
python -m pytest testes -q
```

Os testes verificam a codificação posicional, a atenção multicabeça, as conexões residuais com
pré-normalização, o aprendizado em um abM pequeno e as funções de análise.

## Experimentos

```sh
python -m jupyter notebook ponderada.ipynb
```

Selecione o kernel do ambiente virtual, reinicie-o e execute todas as células em ordem (*Restart Kernel
and Run All Cells*). A matrícula já está preenchida; mantenha os hiperparâmetros originais.

O notebook gera `resultados.json` na raiz do projeto. Salve também o notebook com todas as saídas após
a execução. Os dois arquivos devem corresponder à mesma execução; resultados podem variar entre máquinas
e versões das bibliotecas. A variante usa os dígitos da matrícula (`202510274`) para definir os dados
e as sementes dos experimentos.

A execução incluída foi feita em CPU, com uma thread, Python 3.14.10, PyTorch 2.15.0+cpu e NumPy 2.5.5.
Para usar a mesma configuração de threads no Linux, inicie o Jupyter com:

```sh
OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 python -m jupyter notebook ponderada.ipynb
```

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| `modelo.py` | Codificação posicional senoidal, autoatenção multicabeça e encoder do Transformer. |
| `analise.py` | Regra da maioria, teste de troca e ferramentas de análise. |
| `abm.py` | Gerador de dados, treino e modelos recorrentes fornecidos no enunciado. |
| `ponderada.ipynb` | Experimentos e visualizações, com as saídas da execução. |
| `resultados.json` | Métricas geradas pelo notebook. |
| `testes/` | Suíte de testes fornecida. |
| `caderno-ajustado.html` | Caderno fornecido para preenchimento no navegador e exportação como PDF. |

## Caderno e entrega

Abra `caderno-ajustado.html` no navegador e preencha o caderno conforme as instruções do enunciado.
Use os valores do `resultados.json` da última execução entregue. As respostas ficam salvas no navegador;
use sempre o mesmo computador e navegador durante o preenchimento.

Ao terminar, clique em **Baixar PDF**, escolha **Salvar como PDF** e salve o arquivo como `caderno.pdf`
na raiz do projeto. Esse PDF permanece pendente.

A entrega é o link do repositório no GitHub com `modelo.py`, `analise.py`, `ponderada.ipynb` executado
com as saídas, `resultados.json`, `caderno.pdf` e este README preenchido.
