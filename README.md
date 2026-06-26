# ⚛️ React Frontend — Spring Boot RESTful API

<div align="center">

<img alt="React" src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />

**Interface de usuário dinâmica e responsiva consumindo uma API RESTful corporativa em Java/Spring Boot.**

</div>

---

## 📌 Sobre o Projeto

Este repositório contém a aplicação client-side (Frontend) desenvolvida em **React**. Ele foi projetado para consumir e interagir com o ecossistema do nosso repositório backend: [rest-spring-boot-java](https://github.com/Arthur9288/rest-spring-boot-java).

O frontend integra-se perfeitamente com a API Java, oferecendo uma experiência de usuário fluida e utilizando as melhores práticas do desenvolvimento moderno de interfaces.

---

## ✨ Destaques do Projeto

| Categoria | Tecnologias e Práticas |
|---|---|
| 🔐 **Segurança** | Integração com JWT (JSON Web Token) via Spring Security |
| 🚀 **Roteamento** | Navegação SPA (Single Page Application) com React Router DOM |
| 📡 **Conectividade** | Consumo de APIs RESTful estruturado via Axios |
| 🐳 **DevOps** | Aplicação empacotada em imagem Docker ultraleve (Node.js Alpine) |
| 🎨 **UI/UX** | Design responsivo, moderno e focado na usabilidade |

---

## 🚀 Como Executar a Stack Completa (Fullstack)

Para facilitar a avaliação técnica e o desenvolvimento local, este repositório conta com um arquivo de orquestração Docker completo (`docker-compose-full.yml`). 

**Com apenas um comando, você sobe o Banco de Dados (MySQL), a API Backend (Java) e este Frontend (React).**

### Pré-requisito: apenas Docker instalado

1. Faça o clone deste repositório:
   ```bash
   git clone https://github.com/Arthur9288/rest-with-spring-boot-and-java-frontend.git
   cd rest-with-spring-boot-and-java-frontend
   ```

2. Execute o arquivo de orquestração fullstack:
   ```bash
   docker compose -f docker-compose-full.yml up -d
   ```

O Docker Compose irá baixar e iniciar toda a stack de produção localmente, extraindo as imagens oficiais direto do Docker Hub.

---

## 🌐 Acesso & Autenticação

Após os containers iniciarem:

| Serviço | URL |
|---|---|
| ⚛️ Frontend (React) | [http://localhost:3000](http://localhost:3000) |
| 🌍 API Root (Backend) | [http://localhost:8080](http://localhost:8080) |

Para acessar a interface, utilize o usuário inicial configurado automaticamente pelo sistema:
* **Usuário:** `arthur`
* **Senha:** `admin123`

---

*Desenvolvido e configurado com foco em boas práticas de engenharia de software e DevOps.*
