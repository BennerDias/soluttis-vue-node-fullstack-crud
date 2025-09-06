# Soluttis - Sistema Web Completo 🚀

Este projeto foi desenvolvido com foco em **apresentar um sistema web fullstack** que combina **Frontend em Vue.js** e **Backend em Node.js/Express**, aplicando boas práticas de organização de código, autenticação e manipulação de banco de dados.  

O sistema possui tanto a parte **institucional** (landing page) quanto a parte **administrativa** (CRUD protegido por login).  

---

## 📌 Funcionalidades

✅ Página inicial responsiva com seções institucionais  
✅ Área "Quem Somos"  
✅ Apresentação dos Sócios  
✅ Exibição de Parceiros  
✅ Formulário de contato (Fale Conosco)  
✅ Área administrativa protegida por login  
✅ Sistema de gestão de cadastros (CRUD completo: Criar, Ler, Editar, Deletar)  
✅ Integração real com banco de dados  

---

## 🖼️ Screenshots

### 🏠 Home
![Home](./docs/Home.png)

### ℹ️ Quem Somos
![Quem Somos](./docs/quem_somos.png)

### 👨‍💼 Sócios
![Sócios](./docs/socios.png)

### 🤝 Parceiros
![Parceiros](./docs/parceiros.png)

### 🗂️ Gestão de Cadastros (CRUD)
![Gestão de Cadastros](./docs/gestao_de_cadastros.png)

### 📩 Fale Conosco
![Fale Conosco](./docs/fale_conosco.png)

---

## 🔑 Login de Acesso (Área Administrativa)

Para acessar a área de **Gestão de Cadastros** é necessário realizar login:  

- **Usuário:** `benner`  
- **Senha:** `123456`  

Após o login, o sistema libera acesso ao CRUD, garantindo que apenas usuários autorizados possam manipular os dados.  

---

## ⚙️ Tecnologias Utilizadas

### **Frontend**
- Vue.js 3
- Vue Router
- Bootstrap / BootstrapVue
- PrimeVue (UI components)
- SweetAlert2

### **Backend**
- Node.js
- Express.js
- Dotenv (variáveis de ambiente)
- Integração com Banco de Dados (PostgreSQL/MySQL, configurável)

---

## 📂 Estrutura de Pastas

```bash
soluttis-vue-fullstack/
│
├── backend/               # API em Node.js
│   ├── src/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   └── index.js
│   ├── .env
│   ├── package.json
│   └── server.js
│
├── frontend/              # Aplicação Vue.js
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── views/
│   │   ├── router/
│   │   └── store/
│   ├── babel.config.js
│   ├── vue.config.js
│   ├── package.json
│   └── README.md
│
└── README.md              # Documentação principal
