# 🎙️ Podcast Manager API

Uma API REST desenvolvida em **Node.js** e **TypeScript** para gerenciar e consultar episódios de podcasts em vídeo, organizados por categorias.

O projeto foi criado com fins de estudo, explorando conceitos de desenvolvimento backend sem a utilização de frameworks como Express, utilizando apenas módulos nativos do Node.js.

## 📖 Sobre o Projeto

O Podcast Manager é inspirado na experiência de navegação de plataformas como a Netflix, permitindo centralizar conteúdos de podcasts em vídeo e organizá-los por categorias.

A API disponibiliza endpoints para:

* Listar episódios de podcasts;
* Filtrar episódios pelo nome do podcast;
* Organizar conteúdos por categorias.

## 🚀 Funcionalidades

### Listar episódios

Retorna todos os episódios cadastrados.

### Filtrar episódios

Permite buscar episódios através do nome do podcast.

### Categorias

Cada episódio pode pertencer a uma ou mais categorias:

* Saúde
* Bodybuilder
* Mentalidade
* Humor
* Esporte
* Corrida

---

## 🛠️ Tecnologias Utilizadas

* Node.js
* TypeScript
* HTTP Module (Node.js)
* REST API

---

## 📁 Estrutura do Projeto

```text
src/
├── controllers/
│   └── podcasts-controller.ts
├── routes/
│   └── routes.ts
├── services/
│   └── podcasts-service.ts
├── utils/
│   ├── content-type.ts
│   ├── http-methods.ts
│   └── status-code.ts
├── app.ts
└── server.ts
```

---

## ⚙️ Arquitetura

A aplicação utiliza uma arquitetura simples baseada em:

* **Controllers**: responsáveis por receber as requisições HTTP e retornar as respostas.
* **Services**: responsáveis pela lógica de negócio.
* **Routes**: centralização dos endpoints da API.
* **Utils**: enums e utilitários compartilhados.

## Estrutura do código

---

## 📡 Endpoints

### Listar todos os episódios

```http
GET /api/list
```

#### Resposta

```json
[
  {
    "podcastName": "flow",
    "episode": "CBUM - Flow #319",
    "videoId": "pQSuQmUfS30",
    "cover": "https://i.ytimg.com/vi/pQSuQmUfS30/maxresdefault.jpg",
    "link": "https://www.youtube.com/watch?v=pQSuQmUfS30&t=1386s",
    "categories": [
      "saúde",
      "esporte",
      "bodybuilder"
    ]
  }
]
```

---

### Filtrar episódios por podcast

```http
GET /api/episode?p=flow
```

#### Resposta

```json
[
  {
    "podcastName": "flow",
    "episode": "CBUM - Flow #319",
    "videoId": "pQSuQmUfS30",
    "cover": "https://i.ytimg.com/vi/pQSuQmUfS30/maxresdefault.jpg",
    "link": "https://www.youtube.com/watch?v=pQSuQmUfS30&t=1386s",
    "categories": [
      "saúde",
      "esporte",
      "bodybuilder"
    ]
  }
]
```

---

## 📊 Modelo de Dados

```typescript
interface PodcastEpisode {
  podcastName: string;
  episode: string;
  videoId: string;
  cover: string;
  link: string;
  categories: string[];
}
```

---

## ▶️ Como Executar

### Clonar o repositório

```bash
git clone https://github.com/seu-usuario/podcast-manager-api.git
```

### Entrar no diretório

```bash
cd podcast-manager-api
```

### Instalar dependências

```bash
npm install
```

### Executar em desenvolvimento

```bash
start dev 
```

---

## 🎯 Objetivos de Aprendizado

Este projeto foi desenvolvido para praticar:

* Criação de APIs REST sem frameworks;
* TypeScript;
* Manipulação de requisições HTTP nativas;
* Organização de código em camadas;
* Estruturação de rotas e controllers;
* Boas práticas de backend.

---

## 📄 Licença

Projeto desenvolvido para fins de estudo e aprendizado.
