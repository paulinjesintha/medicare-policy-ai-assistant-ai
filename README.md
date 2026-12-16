# Medicare Policy AI Assistant | Retrieval-Augmented Generation (RAG) with Databricks

Check out the Medical policy AI Assistant App here! - https://medicare-policy-ai-assistant-ai-mrnsvhtvcnqw75focuq58w.streamlit.app

Built an end-to-end RAG application that connects unstructured healthcare policy documents with Databricks-based semantic search and LLM inference to answer questions from official Medicare policy and billing documentation.

The application retrieves relevant policy passages using semantic search and generates context-grounded responses using a Large Language Model (LLM). It provides users with a conversational interface to explore Medicare policy documents, with supporting document and page references.

The project demonstrates the integration of Data Engineering, Generative AI, retrieval systems, application development, authentication, and cloud deployment to build a domain-specific policy assistant.

## Project Overview

Healthcare policy and billing manuals contain extensive documentation that can be difficult and time-consuming to search manually.

With the app, users can ask natural-language questions about Medicare policies and receive answers based on retrieved passages from the source documents.

## Architecture

          Medicare Policy PDF Documents
                       |
                       v
              Document Ingestion
                       |
                       v
             PDF Text Extraction
                       |
                       v
              Text Chunking
             (Overlap + Metadata)
                       |
                       v
                 Delta Lake
                       |
                       v
              Delta Sync Index
                       |
                       v
             Vector Embeddings
                       |
                       v
             Databricks Vector Search
                       |
                       v
             User Natural-Language Query
                       |
                       v
              Semantic Retrieval
                       |
                       v
             Retrieved Policy Context
                       |
                       v
           Databricks GPT-OSS 120B (Large Language Model)
                       |
                       v
             Context-Grounded Answer
                       |
                       v
               Streamlit UI
                       |
                       v
              Github (Version control) 
               
**High-level workflow:**

1. Ingest Medicare policy PDF documents.
2. Extract text from PDFs and preserve page-level metadata.
3. Split extracted text into overlapping chunks.
4. Store the processed chunks in Delta Lake.
5. Generate vector embeddings using a Databricks embedding model.
6. Index document chunks using Databricks Vector Search.
7. Retrieve semantically relevant passages for a user query.
8. Pass retrieved context to an LLM for answer generation.
9. Display the response and supporting document references through a Streamlit application.

## Technology Stack

| Area | Technology |
|---|---|
| Cloud data platform | Databricks |
| Data governance | Unity Catalog |
| Data storage | Delta Lake |
| Change tracking | Delta Change Data Feed |
| Document processing | Python, PDF text extraction |
| Embedding model | GTE Large English `system.ai.gte_large_en_v1_5` |
| Vector database/search | Databricks Vector Search |
| LLM | GPT OSS 120B `system.ai.gpt-oss-120b` |
| Retrieval integration | Databricks AI Search SDK |
| Application framework | Streamlit |
| Backend authentication | Databricks Service Principal / OAuth |
| Version control | Git and GitHub |
| Public application hosting | Streamlit Community Cloud |


## Source Documents

The application uses publicly available Medicare documentation:

1. Medicare Benefit Policy Manual – Chapter 7: Home Health Services.
2. Medicare Claims Processing Manual – Chapter 1: General Billing Requirements.
3. Medicare Managed Care Manual – Chapter 18, Subchapter A: Cost-Based Payment Process and Principles.

The original documents are processed into searchable text chunks while retaining their source-document and page-level metadata.

## Implementation Steps

### 1. Databricks Workspace and Unity Catalog Setup

- Created a dedicated Unity Catalog structure for the project.
- Created the `ca_hospital_etl` catalog.
- Created the `rag` schema.
- Created a Volume to store the source Medicare PDF documents.
- Organized the project resources under the RAG schema.

**Concepts implemented:**
- Unity Catalog
- Catalogs, schemas, and volumes
- Governed data organization
- Databricks workspace resources

### 2. Document Ingestion and Text Extraction

- Uploaded the Medicare policy PDFs into the Unity Catalog Volume.
- Used Python to read and extract text from the PDF documents.
- Processed documents page by page.
- Preserved document names and page numbers for traceability.

**Concepts implemented:**
- Unstructured data ingestion
- PDF text extraction
- Python-based document processing
- Metadata preservation

### 3. Text Chunking and Delta Lake Storage

- Split extracted document text into smaller chunks.
- Implemented approximately 1,000-character chunks with 200-character overlap.
- Preserved metadata for every chunk.
- Created unique chunk identifiers.

Created the Delta table:

`ca_hospital_etl.rag.document_chunks`

**Table columns:**
- `chunk_id`
- `document_name`
- `page_number`
- `chunk_number`
- `chunk_text`

**Concepts implemented:**
- Text chunking
- Overlapping chunk strategy
- Delta Lake
- Delta tables
- Metadata management
- Document traceability

### 4. Delta Change Data Feed Configuration

Enabled Change Data Feed on the document chunks Delta table.

This supports tracking changes to source records and is relevant to maintaining a synchronized search index as document data evolves.

**Concepts implemented:**
- Delta Change Data Feed
- Incremental data synchronization concepts
- Delta table change tracking

### 5. Embedding Model Configuration

Configured the Databricks Foundation Model endpoint:

`system.ai.gte_large_en_v1_5`

Used the embedding model to represent document content as numerical vectors.

These vector representations enable semantic retrieval, allowing the system to identify relevant passages based on meaning rather than relying only on exact keyword matches.

**Concepts implemented:**
- Text embeddings
- Semantic representation
- Embedding model serving
- Vector-based information retrieval

### 6. Vector Search Endpoint and Index Creation

Created a Databricks Vector Search endpoint and configured a Delta Sync index using the document chunks Delta table.

**Source table:**

`ca_hospital_etl.rag.document_chunks`

**Index:**

`ca_hospital_etl.rag.healthcare_document_index`

**Primary key:** `chunk_id`

**Searchable content:** `chunk_text`

Configured the index to synchronize with the source Delta table and verified that the index reached an Online status.

**Concepts implemented:**
- Databricks Vector Search
- Vector Search endpoints
- Delta Sync indexes
- Primary-key configuration
- Source table synchronization
- Semantic search infrastructure

### 7. Retrieval-Augmented Generation (RAG) Pipeline

Implemented the core RAG workflow.

**Query processing:**

1. User submits a natural-language question.
2. The question is used to retrieve relevant document chunks through Vector Search.
3. Retrieved passages and their metadata are assembled into context.
4. The context is passed to the LLM.
5. The LLM generates a response grounded in the retrieved policy content.
6. The application presents the answer with supporting source references.

The generation instructions are designed to reduce unsupported answers by requiring the model to use the retrieved context and indicate when the available documents do not contain sufficient information.

**Concepts implemented:**
- Retrieval-Augmented Generation
- Semantic retrieval
- Context construction
- Prompt engineering
- Grounded LLM responses
- Source attribution
- Hallucination reduction techniques

### 8. LLM Integration

Configured the Databricks-hosted model endpoint:

`system.ai.gpt-oss-120b`

The model is used for natural-language response generation using the retrieved Medicare policy passages as context.

The embedding and generation components have separate responsibilities:

- **Embedding model:** Converts text into vector representations for retrieval.
- **Generation model:** Uses retrieved context to formulate a natural-language response.

**Concepts implemented:**
- Large Language Models
- Model serving
- Foundation Model APIs
- LLM inference
- Prompt-based response generation

### 9. Security and Guardrail Configuration

Configured a guardrail policy for masking sensitive identifiers.

Created a dedicated service principal:

`medicare-policy-assistant-public`

Configured OAuth-based authentication for the application to access Databricks resources without exposing personal access tokens in the public application code.

Application credentials are maintained through Streamlit Secrets rather than being committed to GitHub.

**Concepts implemented:**
- Databricks service principals
- OAuth authentication
- Application-to-platform authentication
- Secrets management
- Sensitive-data masking configuration
- Least-privilege access considerations

### 10. Streamlit Application Development

Developed a Streamlit application named **Medicare Policy Assistant**.

The application provides a conversational interface for users to:

- Submit Medicare policy questions.
- Retrieve relevant policy content.
- Receive LLM-generated answers.
- View supporting source-document information.
- Reference the relevant policy pages.

Integrated the Streamlit frontend with Databricks Vector Search and the model-serving backend.

### 11. Public Application Deployment

End-to-end request flow:

1. User question
2. Streamlit chat interface  
3. Service-principal authentication to Databricks
4. Databricks Vector Search retrieves relevant chunks
5. Retrieved policy text + document/page metadata form the context
6. GPT OSS 120B generates an evidence-grounded answer
7. Streamlit displays the answer + supporting manual + page references


Deployed the Streamlit application through Streamlit Community Cloud.

The application uses Databricks as its backend for retrieval and model inference.

Configured application secrets and service principal authentication to enable the hosted application to communicate with Databricks.

This architecture separates the public-facing application from the underlying data and AI services.

### 12. GitHub Integration and Version Control

Created and configured the GitHub repository:

`medicare-policy-ai-assistant-ai`

Integrated GitHub with the Databricks Git folder.

Implemented the development workflow:

- Updated application code in the Databricks Git folder.
- Committed changes.
- Pushed updates to the GitHub `main` branch.
- Connected the GitHub repository to Streamlit Community Cloud.
- Validated application changes after deployment.

**Concepts implemented:**
- Git integration
- Repository management
- Version control
- Commit and push workflows
- Application deployment from GitHub

## Key Technical Concepts Demonstrated

This project brings together several important Data Engineering and Generative AI concepts:

**Databricks and Data Engineering**
- Unity Catalog governance
- Delta Lake storage
- Delta Change Data Feed
- Structured organization of unstructured documents
- Metadata management
- Incremental synchronization concepts

**Generative AI and RAG**
- Document ingestion and preprocessing
- Text chunking and overlap
- Embedding generation
- Vector Search
- Semantic retrieval
- Retrieval-Augmented Generation
- Context-grounded LLM responses
- Prompt engineering
- Source attribution

**Application Engineering and Security**
- Databricks Model Serving
- Foundation Model integration
- Databricks AI Search SDK
- Streamlit application development
- Service principal authentication
- OAuth
- Secrets management
- GitHub integration
- Cloud application deployment


## Future Enhancements

Potential areas for further development include:

- Hybrid search combining keyword and semantic retrieval.
- Retrieval evaluation using precision, recall, and relevance metrics.
- Reranking retrieved passages.
- Automated document ingestion and index refresh workflows.
- Conversation history and multi-turn context management.
- Expanded document coverage and additional policy manuals.
- Automated evaluation of answer quality and source-grounding accuracy.
- Monitoring model latency, retrieval performance, and inference costs.


*This project uses publicly available Medicare policy documents and is intended for technical demonstration and educational purposes. It is not an official CMS application and does not replace official policy guidance.*
