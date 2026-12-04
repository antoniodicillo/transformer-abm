# Ponderada: um Transformer para o abM

**Nome:** Antonio Di Cillo
**Matrícula:** A2025.1A.0224

## Estrutura do repositório

```text
ponderada-abm/
├── README.md              # Guia do repositório e instruções para rodar os testes
├── .gitignore             # Exclui caches e o ambiente virtual do Git
├── abm.py                 # Gera os dados do abM, define os modelos recorrentes e reúne as rotinas de treino e avaliação
├── modelo.py              # Implementa o Transformer, com codificação posicional e atenção multicabeça
├── analise.py             # Implementa a regra da maioria, o teste de troca e a análise da atenção
├── ponderada.ipynb        # Executa os experimentos e compara o Transformer com modelos recorrentes
├── resultados.json        # Armazena as métricas e configurações geradas pelo notebook
├── caderno.pdf            # Registra os resultados e as respostas da atividade
├── requirements.txt       # Lista as dependências do projeto
└── testes/
    ├── conftest.py         # Configura o caminho de importação para os testes
    ├── test_analise.py     # Testa a regra da maioria e o teste de troca
    └── test_modelo.py      # Testa os componentes e o aprendizado do Transformer
```

## Como rodar os testes

```sh
python -m pip install -r requirements.txt
python -m pytest testes -q
```
