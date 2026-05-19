# 🎧 Podcast Manager

## 📌 Sobre o projeto

O **Podcast Manager** é uma API inspirada em plataformas de streaming como a Netflix, voltada para a organização e centralização de episódios de podcasts em formato de vídeo.

A ideia do projeto é simular uma experiência moderna de catálogo de podcasts, onde os usuários podem explorar episódios de forma organizada, filtrada e categorizada — como se estivessem navegando em um serviço de streaming exclusivo para podcasts 🎬🎧.

---

## 🚀 Funcionalidades

- 📂 Listagem de episódios organizados por categorias (ex: saúde, esporte, mentalidade, humor)
- 🔎 Filtro de episódios por nome do podcast
- 🎯 Estrutura preparada para expansão (novos filtros, busca avançada, recomendações)

---

## 🎬 Como funciona (estilo streaming de podcasts)

Os episódios são exibidos como um catálogo de mídia, contendo informações como:

- Nome do podcast
- Episódio
- Thumbnail de capa
- Link do vídeo (YouTube)
- Categorias associadas

---

## 📡 Endpoints

### 📺 Listar todos os episódios por categoria

- **Endpoint:** `GET /list`
- **Descrição:** Retorna todos os episódios organizados em categorias, simulando uma “homepage de streaming”.

#### 📦 Exemplo de resposta:

```json
[
  {
    "podcastName": "flow",
    "episode": "CBUM - Flow #319",
    "videoId": "pQSuQmUfS30",
    "cover": "https://i.ytimg.com/vi/pQSuQmUfS30/maxresdefault.jpg",
    "link": "https://www.youtube.com/watch?v=pQSuQmUfS30",
    "categories": ["saúde", "esporte", "bodybuilder"]
  },
  {
    "podcastName": "flow",
    "episode": "RUBENS BARRICHELLO - Flow #339",
    "videoId": "4KDGTdiOV4I",
    "cover": "https://i.ytimg.com/vi/4KDGTdiOV4I/maxresdefault.jpg",
    "link": "https://www.youtube.com/watch?v=4KDGTdiOV4I",
    "categories": ["esporte", "corrida"]
  }
]

🔎 Filtrar episódios por podcast
Endpoint: GET /episode?podcastName={nome}
Descrição: Retorna todos os episódios de um podcast específico.
📌 Exemplo de requisição:
GET /episode?podcastName=flow
🧰 Tecnologias utilizadas
🟦 TypeScript — tipagem e robustez no código
⚙️ Node.js — execução do servidor
📦 Tsup — build e empacotamento da aplicação
⚡ Tsx — execução rápida de TypeScript em desenvolvimento
🧩 @types/node — suporte de tipagem para Node.js
▶️ Como executar o projeto
# Clone o repositório
git clone https://github.com/seu-usuario/podcast-manager.git

# Acesse a pasta
cd podcast-manager

# Instale as dependências
npm install

# Execute em modo desenvolvimento
npm run start:dev
