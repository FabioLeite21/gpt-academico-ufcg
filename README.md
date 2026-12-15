# Treinamento e Avaliação de Modelo GPT do Zero (UFCG)

Autor: Fábio de Araújo Leite Medeiros

Instituição: Universidade Federal de Campina Grande (UFCG)



Repositório contendo o código de treinamento, avaliação (cálculo de *Bits per Byte* - BPB) e o artigo científico referente ao estudo comparativo entre a arquitetura GPT Vanilla (`LayerNorm`) e sua variante com `RMSNorm`.

## Estrutura do Repositório

```text
.
├── artigo
│   └── artigo.pdf                    # Artigo completo com metodologia, resultados e análise
├── checkpoints                       # Checkpoints congelados dos modelos finais (não versionados no Git se >100MB; ver links/hashes abaixo)
│   ├── checkpoint_vanilla.pt
│   └── checkpoint_rmsnorm.pt
├── notebook
│   └── treinamento_gpt_ufcg.ipynb    # Notebook principal (pipeline completo: tokenização, treino e função evaluate)
└── README.md
```
**Localização da função evaluate:** A função principal evaluate(...), responsável por verificar a integridade do checkpoint (SHA-256) e calcular o Bits per Byte (BPB) sobre um arquivo de texto arbitrário, está implementada diretamente nas células finais do notebook notebook/treinamento_gpt_ufcg.ipynb, compartilhando o mesmo tokenizador (TokenizadorUFCG), DataLoader e construtores de modelo (GPTModel e criar_gpt_com_rmsnorm) utilizados no treinamento.
