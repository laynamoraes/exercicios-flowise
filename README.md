# 🤖 Desafio Flowise

Este repositório contém a solução para o desafio de criação de agentes especialistas, utilizando as ferramentas **Flowise** e **Qdrant**, integradas com o modelo **Gemini** (Google AI Studio). É um desafio proposto no **Orion Bootcamp** da **New Rizon**.

<br>

## 🛠️ Pré-requisitos

Para replicar o ambiente e executar os fluxos, são necessárias as seguintes chaves e ferramentas:

### 🔑 API Keys
Duas chaves de API são essenciais para a integração do sistema:

* **Gemini (Google AI Studio):** Chave de acesso para o modelo de linguagem.
    * **Geração:** Crie uma chave acessando `https://aistudio.google.com/app/apikey`, clicando em "Create API Key", escolhendo ou criando um projeto, e copiando a chave gerada.
* **Qdrant (Vector Store):** Chave para acesso à API do Qdrant.
    * **Geração (Localhost):** Acesse o Qdrant Dashboard em `http://localhost:6333/dashboard`, vá em `Settings → API Keys`, clique em "Add Key", e copie a chave exibida.

### 🐳 Ambiente
O ambiente é executado via Docker:
* Acesse o `docker-compose`.
* Execute o Flowise no seu localhost.
* Crie as credenciais do Gemini e Qdrant.

<br>

## 🎯 Exercício 1: Criação de Document Stores (Qdrant)

**Objetivo:** Criar três bases vetoriais separadas, uma para cada agente especializado.

![](./exercicio-01/document-store.png)

<br>

## 🚦 Exercício 2: Fluxo Condicional com 3 Agentes

**Objetivo:** Criar três agentes especialistas conectados às suas bases e um classificador de intenção que roteia perguntas automaticamente.

### 🧠 Agentes Especialistas [cite: 49]
* **Agente Economia:** Responde perguntas o cenário bancário brasileiro.
* **Agente Saúde:** Responde perguntas sobre nutrição e o impacto na prevenção de doenças crônicas.
* **Agente Tecnologia:** Responde perguntas de IA Generativa, software e inovação.

![](./exercicio-02/gemini-agents.png)