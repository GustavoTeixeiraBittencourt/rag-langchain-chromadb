# Build-to-Learn: RAG com LangChain e ChromaDB

Projeto educacional para aprender na prática como construir um sistema de **RAG (Retrieval-Augmented Generation)** — uma técnica que permite fazer perguntas sobre documentos usando LLMs, com objetivo de fortalecer os meus conhecimentos em Inteligência Artificial(IA)

## Como funciona

```
PDF → Chunks → Embeddings → ChromaDB → Pergunta → Resposta
```

1. Um PDF é carregado e dividido em pedaços (chunks)
2. Cada chunk é transformado em embedding (vetor numérico) pela OpenAI
3. Os vetores são salvos localmente no ChromaDB
4. Ao fazer uma pergunta, os chunks mais relevantes são recuperados
5. O LLM (GPT-3.5-turbo) gera a resposta com base nesses chunks

## Tecnologias

- [LangChain](https://python.langchain.com/) — orquestração do pipeline de RAG
- [ChromaDB](https://www.trychroma.com/) — banco de vetores local
- [OpenAI API](https://platform.openai.com/) — embeddings e geração de texto
- [PyPDF](https://pypdf.readthedocs.io/) — leitura de PDFs

## Pré-requisitos

- Python 3.10+
- Conta na OpenAI com créditos disponíveis

## Instalação

```bash
# Clone o repositório
git clone <url-do-repositorio>
cd artificial-intelligence

# Crie e ative um ambiente virtual
python -m venv venv
source venv/bin/activate

# Instale as dependências
pip install langchain langchain-openai langchain-chroma langchain-community
pip install chromadb pypdf python-dotenv
```

## Configuração

Copie o arquivo de exemplo e adicione sua chave da OpenAI:

```bash
cp .env.example .env
```

Edite o `.env`:

```
OPENAI_API_KEY=sk-proj-sua-chave-aqui
```

## Uso

1. Coloque seu arquivo PDF na pasta do projeto
2. Abra o notebook `rag.ipynb`
3. Atualize o nome do arquivo na célula 5:
   ```python
   pdf_link = "seu-arquivo.pdf"
   ```
4. Execute todas as células em ordem
5. Digite sua pergunta quando solicitado

## Estrutura do projeto

```
artificial-intelligence/
├── rag.ipynb           # Notebook principal
├── .env                # Chave da API (não vai para o GitHub)
├── .env.example        # Modelo de configuração
├── .gitignore
├── README.md
└── text_index/         # Índice do ChromaDB (gerado automaticamente)
```
