# Mem0 Tutorial - Open Source Setup

This repository contains example notebooks demonstrating how to integrate Mem0's memory capabilities with various frameworks (CrewAI, LangChain, and LangGraph) using the open-source version of Mem0. The examples are adapted from the official [Mem0 documentation](https://docs.mem0.ai/) to work with a self-hosted Mem0 setup.

## Overview

Mem0 is an adaptive memory engine that can be integrated into AI applications. This tutorial focuses on using the open-source version of Mem0, which provides:

- **Full Control**: Tune every component (LLMs, vector stores, etc.) within your environment
- **Offline Ready**: Keep memory on your own network for privacy and compliance
- **Extendable**: Customize and modify the codebase to suit your needs

## Key Differences from Official Documentation

The main difference between these notebooks and the official Mem0 documentation is the infrastructure setup:

- **Official Docs**: Use Mem0's cloud version
- **This Repository**: Uses the OSS version with local Qdrant setup

## Prerequisites

1. Docker (for running Qdrant)
2. Python 3.8+
3. API keys for:
   - OpenAI
   - SerperDev (for CrewAI example)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/OmarKhaled0K/mem0-tutorial.git
cd mem0-tutorial
```

2. Install required packages:
```bash
pip install mem0ai crewai crewai-tools langchain langgraph python-dotenv
```

3. Start Qdrant (vector store):
```bash
docker run -p 6333:6333 -p 6334:6334 \
    -v "$(pwd)/qdrant_storage:/qdrant/storage:z" \
    qdrant/qdrant
```

## Notebooks

The repository includes the following notebooks:

1. `mem0_with_crewai.ipynb`: Integration with CrewAI for agent-based systems
2. `mem0_with_langchain.ipynb`: Integration with LangChain
3. `mem0_with_langgraph.ipynb`: Integration with LangGraph

Each notebook demonstrates:
- Basic setup and configuration
- Memory initialization
- Framework-specific integration
- Example use cases

## Local Configuration

The examples use a local configuration for Mem0:

```python
config = {
    "vector_store": {
        "provider": "qdrant",
        "config": {"host": "localhost", "port": 6333},
    },
    "llm": {
        "provider": "openai",
        "config": {"model": "gpt-4.1-mini", "temperature": 0.1},
    },
    "embedder": {
        "provider": "openai",
        "config": {"model": "text-embedding-3-large"},
    },
    "reranker": {
        "provider": "huggingface",
        "config": {"model": "BAAI/bge-reranker-base"},
    },
}
```

## Contributing

Feel free to contribute to this repository by:
1. Forking the repository
2. Creating your feature branch
3. Committing your changes
4. Opening a pull request

## Contact

- **Author**: Omar Khaled
- **Email**: [omarkhaledcvexpert@gmail.com](mailto:omarkhaledcvexpert@gmail.com)
- **LinkedIn**: [Omar Khaled](https://www.linkedin.com/in/dsomarkhaled/)

## Resources

- [Mem0 Official Documentation](https://docs.mem0.ai/)
- [Mem0 Open Source Overview](https://docs.mem0.ai/open-source/overview)
- [Repository Link](https://github.com/OmarKhaled0K/mem0-tutorial)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
