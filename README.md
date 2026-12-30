RAG with LangChain & Local FAISS (Phase 2: RAG & Citations)
A modular Retrieval-Augmented Generation (RAG) notebook built in Google Colab using LangChain LCEL, local Hugging Face embeddings, and FAISS. It includes chunked document indexing, [Chunk X] citation formatting, a RunnableParallel retrieval pipeline, and an L2-distance out-of-context guard.

Architecture & Pipeline
Plaintext
Transcript / Document Input
        │
        ▼
RecursiveCharacterTextSplitter (chunk_size=1000, chunk_overlap=200)
        │
        ▼
HuggingFaceEmbeddings (sentence-transformers/all-MiniLM-L6-v2)
        │
        ▼
FAISS Vector Store  ──►  similarity_search_with_score() (Threshold Guard)
        │
        ▼
Retriever (k=4) ──► format_docs_with_citations() ([Chunk X])
        │
        ▼
RunnableParallel ({ "context": ..., "question": RunnablePassthrough() })
        │
        ▼
[Pending] prompt | llm | StrOutputParser()
Tech Stack
Python (Google Colab)

langchain-core (PromptTemplate, RunnableParallel, RunnablePassthrough, RunnableLambda, StrOutputParser)

langchain-text-splitters (RecursiveCharacterTextSplitter)

langchain-community (FAISS)

langchain-huggingface & sentence-transformers (all-MiniLM-L6-v2)

youtube-transcript-api (used during initial ingestion attempts)

Workarounds Applied in Colab
Modular LangChain imports: Migrated RecursiveCharacterTextSplitter from langchain.text_splitter to langchain_text_splitters.

YouTube IP blocking (RequestBlocked): Google Colab cloud IPs were blocked by YouTube transcript requests, so ingestion switched to manual/local text strings for pipeline testing.

Paid embedding fallback (OpenAIError): Replaced OpenAIEmbeddings with local HuggingFaceEmbeddings(model_name="sentence-transformers/all-MiniLM-L6-v2")
