# Vector Databases na prática: busca semântica com HuggingFace + ChromaDB

Atividade sobre **Vector Databases**: uma pequena aplicação em Python que usa um modelo de embeddings da biblioteca HuggingFace (`sentence-transformers`) e o banco vetorial **ChromaDB** para fazer busca semântica em uma FAQ de loja online.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SEU-USUARIO/NOME-DO-REPOSITORIO/blob/main/vector_databases_hf.ipynb)

## Problema

Uma central de ajuda recebe perguntas escritas de formas muito diferentes, como "quero meu dinheiro de volta" ou "onde está minha encomenda?". Uma busca por palavra-chave só encontra a resposta quando a pergunta usa as mesmas palavras do texto, e isso quase nunca acontece.

No notebook, a busca por palavra-chave foi testada com 5 perguntas e não recuperou o documento correto em nenhuma delas.

## Solução

Em vez de comparar palavras, comparamos **vetores** que representam o significado dos textos:

```
textos -> modelo HuggingFace -> embeddings (384 dim) -> ChromaDB -> consulta vetorizada -> top-k mais similares
```

1. Os 15 documentos da FAQ são convertidos em embeddings com o modelo `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`.
2. Os vetores, os textos e as categorias (metadados) são guardados em uma coleção do ChromaDB com distância cosseno.
3. A pergunta do usuário passa pelo mesmo modelo e o ChromaDB devolve os documentos mais próximos.
4. A busca também pode ser combinada com filtro por categoria.

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `vector_databases_hf.ipynb` | Notebook com todo o código (baseline, embeddings, ChromaDB, busca, filtro e visualização PCA) |
| `README.md` | Este arquivo |

## Como executar

### Opção 1: Google Colab (recomendada)

1. Clique no botão "Abrir no Colab" acima (ou envie o `.ipynb` em [colab.research.google.com](https://colab.research.google.com)).
2. Vá em **Ambiente de execução > Executar tudo**.
3. Na primeira execução o modelo da HuggingFace é baixado automaticamente.

### Opção 2: Localmente

Requer Python 3.10 ou superior.

```bash
git clone https://github.com/lucaslm88/vector-databases-huggingface.git
cd vector-databases-huggingface
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install sentence-transformers chromadb scikit-learn matplotlib pandas jupyter
jupyter notebook vector_databases_hf.ipynb
```

## Tecnologias

- Python
- [sentence-transformers](https://www.sbert.net/) (HuggingFace)
- [ChromaDB](https://www.trychroma.com/)
- scikit-learn, matplotlib e pandas (visualização e tabela comparativa)

## Limitações e próximos passos

- A base tem só 15 documentos, então o ganho de desempenho do índice vetorial só aparece em escala.
- A qualidade da busca depende do modelo de embeddings escolhido.
- Próximo passo: usar os trechos recuperados como contexto para um LLM, formando um sistema **RAG**.

## Autores

- Lucas Leite de Mello
- Eduardo Castellani
- Guilherme Enis
- Felipe Julidori 
