Welcome to the rag-data-ingestion-pipeline wiki!

RAG Data Ingestion Pipeline for Large-Scale ML Workloads

This repository contains a scalable and modular pipeline for ingesting large-scale datasets into vector databases to power Retrieval-Augmented Generation (RAG) applications.

Key Features

✅ Efficient Vector Embedding Generation using Ray for parallel processing
✅ Storage in OpenSearch (HNSW) for fast approximate nearest neighbor (ANN) search
✅ Storage in PostgreSQL with pgvector for exact k-NN retrieval
✅ ETL Pipeline for processing millions of records
✅ Optimized for Large-Scale ML Workloads

🔗 How to Use:
	1.	Convert raw data (JSONL) to Parquet format
	2.	Generate vector embeddings using Ray
	3.	Store embeddings in OpenSearch & PostgreSQL (pgvector)
	4.	Query for contextual document retrieval in RAG workflows