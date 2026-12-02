# Projeto Aplicado I: Análise exploratória da evolução de preços da Cesta Básica em Curitiba

## Identificação
* Disciplina: Projeto Aplicado I
* Instituição: Universidade Presbiteriana Mackenzie (EaD)
* Grupo: 9
* Integrantes:
  * Caio Felipe Correa (10764072)
  * Jennifer Lins Baia da Silva (10756227)
  * Nilton Cesar Marques dos Santos (10733175)

## Links
* Vídeo da apresentação (Etapa 4): [https://www.youtube.com/watch?v=36_QizIhGTk](https://www.youtube.com/watch?v=36_QizIhGTk)
* Documento final (etapas 1 a 4): [`docs/etapa4.pdf`](docs/etapa4.pdf)
* Slides da apresentação: [`docs/etapa4.pptx`](docs/etapa4.pptx)

## Empresa-alvo: Prefeitura de Curitiba (programa Clique Economia)
O Clique Economia é um serviço de utilidade pública da Prefeitura de Curitiba. Equipes da Secretaria Municipal de Segurança Alimentar e Nutricional pesquisam os preços praticados nos supermercados da capital, e os resultados ficam disponíveis no portal de dados abertos do município para auxiliar o cidadão na pesquisa de preços.

* Abrangência: município de Curitiba, com os preços de diversas redes de supermercados.
* Transparência de dados: a base é pública e atualizada periodicamente com novas coletas.
* Uso neste projeto: os mesmos registros usados para consultar o preço do dia permitem também olhar o histórico e comparar redes.

## O projeto
O projeto é uma análise exploratória dos preços do Clique Economia para medir quanto custa a cesta básica em Curitiba, como esse custo mudou e quanto ele varia entre as redes. A cesta usa os 13 itens e as quantidades mensais da metodologia da Pesquisa Nacional da Cesta Básica de Alimentos do DIEESE (Região 3).

As perguntas que a análise responde:
1. Como o preço dos itens da cesta evoluiu ao longo do tempo?
2. Há redes consistentemente mais baratas ou mais caras?
3. Quanto custa a cesta em cada rede e qual é a diferença entre a mais barata e a mais cara?
4. Quais itens mais contribuíram para a alta ou a queda do custo?
5. Quais registros são erros de coleta e quais são preços legítimos fora do padrão?

## Etapas e entregas

| Etapa | Entrega | Data | Arquivo |
| :--- | :--- | :--- | :--- |
| 1 | Apresentação do projeto, objetivos, metas e cronograma | 20/09/2026 | `docs/Etapa 1.pdf` |
| 2 | Proposta analítica e análise exploratória de dados | 12/10/2026 | `docs/etapa2.pdf` |
| 3 | Documento consolidado (etapas 1 e 2) e roteiro do *data storytelling* | 09/11/2026 | `docs/etapa3.pdf` |
| 4 | Documento final, slides, narração e vídeo da apresentação | 13/12/2026 | `docs/etapa4.pdf`, `docs/etapa4.pptx`, `docs/etapa4.mp4` |

## Dataset
Os dados foram extraídos do dataset [Clique Economia Dados (Curitiba)](https://www.kaggle.com/datasets/paulogladson/clickeconomiadados) no Kaggle. O arquivo `dataset/dataset.zip` contém o `final.csv` (separador `;`), com 4.396.534 registros e 11 colunas, coletados entre 01/03/2019 e 11/09/2026.

### Dicionário de dados
| Variável | Descrição |
| :--- | :--- |
| `data_pesquisa` | Data em que a coleta de preços foi realizada no estabelecimento. |
| `id_empresa` | Identificador da filial. Não é único no conjunto: o mesmo número aparece em redes diferentes, e 11,19% dos registros não têm esse campo. |
| `rede` | Nome da rede de supermercados, com variações de grafia (100 nomes antes da normalização). |
| `codigo_categoria` | Código da categoria do produto (0 a 9), sem dicionário que explique cada código. |
| `id_produto` | Código do produto, em geral EAN-13. |
| `descricao` | Nome do produto, marca e tamanho da embalagem em texto livre. A partir de abril de 2023 segue o padrão "nome -marca -tamanho". |
| `preco_regular` | Preço padrão de venda do produto no varejo. |
| `preco_atacado` | Preço reduzido aplicado para compras em quantidade. |
| `preco_atacado_qtd` | Quantidade mínima para o preço de atacado. Vale zero em todos os registros e foi descartada. |
| `preco_promocao` | Preço do produto quando está em oferta temporária. |
| `preco_fidelidade` | Preço exclusivo para clientes de programas de fidelidade. |

Nas análises, os quatro preços foram reduzidos a um único preço efetivo (promoção, regular, fidelidade e atacado, nessa ordem). O preço por quilo, litro ou dúzia só pôde ser calculado a partir de abril de 2023, quando a descrição passou a trazer o tamanho da embalagem.

## Estrutura do repositório
* `/dataset`: arquivo `dataset.zip` com o `final.csv` do Kaggle.
* `/docs`: documentos de cada etapa (`.pdf` e `.tex`), slides (`etapa4.pptx`), vídeo (`etapa4.mp4`) e texto da narração (`narracao-elevenlabs.txt`).
  * `images/`: gráficos usados nos documentos e nos slides.
  * `figuras/`: gráficos da análise inicial.
  * `references/`: metodologias da cesta básica do DIEESE.
* `/scripts`: notebook `exploration.ipynb` com a limpeza, o cálculo da cesta e os gráficos, e o `requirements.txt` com as dependências.

### Como executar a análise
Requer Python 3.12 ou superior (testado com 3.15).

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r scripts/requirements.txt
cd scripts
jupyter notebook exploration.ipynb
```
O notebook lê o `../dataset/dataset.zip` diretamente, em blocos de 500 mil linhas, e grava os gráficos em `../docs/images`.

## Tecnologias utilizadas
* Linguagem: Python
* Bibliotecas: pandas, NumPy, Matplotlib e seaborn
* Ambiente: Jupyter Notebook

## Uso de inteligência artificial
A narração do vídeo foi gerada com a ElevenLabs. O Kiro, com o modelo Sonnet 5.5, foi usado como apoio na redação e na revisão dos textos da narração e dos documentos. A ideia do trabalho, a escolha da base e dos métodos, a análise dos dados e a interpretação dos resultados são do grupo.
