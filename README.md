# 🚀 NASA Assistant: RAG & Chatbot com LangChain

Este projeto prático foi desenvolvido para a disciplina de **Processamento de Linguagem Natural (2026-Q3)** da Universidade Federal do ABC (UFABC).

Trata-se de um assistente inteligente especializado em astronomia e exploração espacial que utiliza o framework **LangChain** para implementar um sistema de **Geração Aumentada por Recuperação (RAG)** integrado a APIs oficiais da NASA e ao modelo de linguagem GPT da OpenAI.

---

## 📋 Funcionalidades

- **RAG Avançado**: Indexação semântica e recuperação de informações em tempo real de múltiplas fontes espaciais.
- **Interface Interativa**: Chatbot integrado construído com **Gradio**, permitindo interações dinâmicas e exibição direta de mídias espaciais.
- **Suporte Multimídia**: Extração e exibição automática de imagens astronômicas, descrições detalhadas e textos alternativos (Alt) para acessibilidade.

---

## 🛰️ APIs da NASA Integradas

O assistente consome dados dinâmicos diretamente de três APIs da NASA:
1. **APOD (Astronomy Picture of the Day)**: Captura as imagens diárias do cosmos acompanhadas de suas explicações científicas.
2. **NeoWs (Near Earth Object Web Service)**: Monitora e coleta informações sobre asteroides que se aproximam da Terra, permitindo consultas sobre diâmetro, velocidade e potencial de perigo.
3. **NASA Image and Video Library**: Permite a busca semântica ativa por imagens e fotografias espaciais de missões como Artemis, Marte e Saturno.

---

## 🛠️ Tecnologias Utilizadas

- **[LangChain](https://github.com/langchain-ai/langchain)**: Framework orquestrador para processamento dos documentos, divisão de texto (spliter) e criação da cadeia de busca (Retrieval).
- **[FAISS](https://github.com/facebookresearch/faiss)**: Banco de dados vetorial local de alta performance utilizado para armazenar os embeddings e realizar buscas por similaridade.
- **OpenAI Embeddings & Chat GPT**: Geração de vetores semânticos de alta fidelidade e síntese final das respostas em português brasileiro.
- **Gradio**: Framework de UI para disponibilizar uma interface web amigável e interativa.

---

## 🚀 Como Executar o Projeto
Colab: https://colab.research.google.com/drive/1xZxyGv0r9LQ1rRME8yacWJ4nI1npRtGN#scrollTo=a6AkE6iW0c3o (https://tinyurl.com/36w8ht4e)
Slides: https://tinyurl.com/tp5ek9u5
Você pode executar este projeto diretamente no **Google Colab**:

1. Abra o arquivo do notebook no ambiente do Colab.
2. Adicione suas chaves de API (`OPENAI_API_KEY` e `NASA_API_KEY`) ao executar a célula de configurações iniciais ou utilizando os Secrets do Colab.
3. Execute todas as células para instalar as dependências, carregar o banco de dados e iniciar a interface do Gradio.
4. Utilize o link público gerado pelo Gradio para interagir com o assistente diretamente pelo navegador!
