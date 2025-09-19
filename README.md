# Mini-rag

this is minimal implementation RAG model for question answering

## Requirements

- Python 3.8 or later

### Install Python using MiniConda

1) Download and install MiniConda from [here](http://docs.anaconda.com/free/miniconda/#quick-command-line-install)

2) Create a new environment using following command:
```bash
$ conda create -n mini-rag-app python 3.8
```
3) activate the environment:
```bash
$ conda activate mini-rag-app
```
## (Optional) Setup your command line interface for better readablility

```bash
export PS1="\[003[01;32m\]\u@\h:\w\n\[\003[00m\]\$ "
```
## Installation

### Install the required packages

```pash
$ pip install -r requirements.txt
```

### Setup the environment variables

```bash
$ sc .env.example .env
```

Set you environment variable in the `.env` file. like `OPENAI_API_KEY` value

### Run the FastAPI server

```bash
$ uvicorn main:app --reload --host 0.0.0.0 --port 5000
```

### Postman Collection

Dowload the Postman Collection from [\assets\mini-rag-app.postman_collection.json](\assets\mini-rag-app.postman_collection.json)