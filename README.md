# 📝 TodoList API

[![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-brightgreen?style=for-the-badge&logo=springboot)](https://spring.io/projects/spring-boot)
[![Docker](https://img.shields.io/badge/Docker-Enabled-blue?style=for-the-badge&logo=docker)](https://www.docker.com/)
[![Render](https://img.shields.io/badge/Render-Deployed-black?style=for-the-badge&logo=render)](https://render.com/)

Uma API robusta para gerenciamento de tarefas (To-do List), desenvolvida com foco em boas práticas de programação, persistência de dados e containerização.

---

## 🚀 Link do Projeto
O projeto está hospedado e pode ser acessado aqui:  
🔗 [https://todolist-arft.onrender.com](https://todolist-arft.onrender.com)
Para testar a API, envie um POST para /users/ com o seguinte JSON "{
    "name": "Henrique",
    "userName": "Henriquesnts",
    "password": "12345"
}"

> **Nota:** Como o projeto está no plano gratuito da Render, a instância pode entrar em estado de hibernação. Caso o primeiro acesso demore (cerca de 30-50 segundos), é apenas o servidor "acordando".

---

## 🛠 Tecnologias Utilizadas

* **Linguagem:** Java 21
* **Framework:** Spring Boot 3
* **Segurança:** Filtros de autenticação customizados (Basic Auth)
* **Banco de Dados:** H2 Database (em memória para fins de demonstração)
* **Infraestrutura:** Docker (Multi-stage Build)
* **Deploy:** Render Cloud

---

## 📋 Funcionalidades

- [x] Cadastro de usuários com criptografia de senha (BCrypt).
- [x] Criação de tarefas com título, descrição e prioridade.
- [x] Validação de datas (não permite tarefas no passado).
- [x] Autenticação de usuário para proteger as rotas.
- [x] Filtro de busca de tarefas por usuário logado.

---

## 🐳 Como rodar o projeto localmente (Docker)

Se você tem o Docker instalado, pode rodar o projeto com apenas dois comandos:

1. **Build da imagem:**
   ```bash
   docker build -t todolist-app .
<img width="1600" height="865" alt="WhatsApp Image 2026-04-23 at 22 42 43" src="https://github.com/user-attachments/assets/37d40f4e-476f-4a40-a15f-581c81f0663d" />

