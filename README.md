# 365 QA Chatbot
This projects required the user to implement create a chatbot. The chatbot should provide information related to the document "Introduction to Tableau course by Ned Krastev."
#


## Setup & Requirements
### Software
Download [JupyterNotebook](https://jupyter.org/) for the IDE and the [Anaconda](https://www.anaconda.com/download) for the custom enviroments. Within Annaconda prompt input this: 
 - conda create --name langchain_env python=3.10.10
 - conda activate langchain_env
### Dependencies
Download these dependencies while the "langchain_env" is active
 - pip install python-dotenv
 - pip install langchain-core
 - pip install langhcain-community
 - pip install langchain-text-splitter
 - pip install langchain-chroma
 - pip install openai langchain-openai
 - pip install pypdf
### API key 
Create an API key using this [link](https://platform.openai.com/docs/models). Then create a create .env file and insert your api key. 
 - OPENAI_API_KEY="your_actual_key_here"
We're setting up an OpenAI api key as an environement variable so we can autimatically authenticate without having to initialize state the API key each time we create a new project. This is possible
 - %load_ext dotenv
 - %dotenv
