# Medical Chatbot

A conversational AI chatbot for medical queries, built with LangChain, Flask, AWS, and Pinecone.

## Features

- Natural language understanding for medical questions
- Contextual conversation management using LangChain
- Fast, scalable backend with Flask
- Secure deployment and storage on AWS
- Semantic search and vector storage with Pinecone

## Tech Stack

- **LangChain**: Conversational AI framework
- **Flask**: Python web server
- **AWS**: Cloud deployment and storage
- **Pinecone**: Vector database for semantic search

## Getting Started

1. **Clone the repository**
    ```bash
    git clone https://github.com/TausifM/Medical-Chatbot-LLM-LangChain-Pinecone-Flask-AWS
    cd medical-chatbot
    ```

2. **Steps to create a conda environment**
    ```bash
    conda create -n medical-chatbot python=3.10 -y
    conda activate medical-chatbot
    conda env list # to check the environment
    ```

3. **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```

4. **Set up environment variables**
    - AWS credentials
    - Pinecone API key

5. **Run the Flask app**
    ```bash
    flask run
    ```

## Usage

- Access the chatbot via the provided web interface or API endpoint.
- Ask medical questions and receive AI-powered responses.

## License

MIT License

---

*This project is for educational purposes only and does not provide medical advice.*