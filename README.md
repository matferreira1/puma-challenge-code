# Desafio PUMA

**Desenvolvido por:** Matheus Ferreira (Matrícula: 200024949)

## 📝 Sobre o projeto

Este projeto foi desenvolvido como parte do processo seletivo do PUMA (Programa de Mentoria Acadêmica). A ideia é bem simples: uma aplicação web que permite buscar e favoritar usuários do GitHub, criando sua própria lista personalizada de desenvolvedores interessantes.

A aplicação funciona como uma espécie de "agenda de contatos" para desenvolvedores - você pode pesquisar qualquer usuário do GitHub, adicionar até 5 favoritos, marcar os mais especiais com uma estrela e organizar sua lista como preferir.

## ✨ Funcionalidades

- **Busca de usuários**: Digite qualquer username do GitHub e adicione à sua lista
- **Lista de favoritos**: Mantenha até 5 usuários em sua lista pessoal
- **Sistema de estrelas**: Marque seus usuários favoritos com uma estrela dourada
- **Organização**: Ordene sua lista como quiser
- **Links diretos**: Acesse rapidamente o perfil completo no GitHub
- **Interface limpa**: Design simples e intuitivo usando Vue.js + Vuetify

##  Tecnologias utilizadas

### Backend (Node.js)
- **Express.js** - Framework web minimalista
- **Axios** - Para integração com a API do GitHub
- **CORS** - Habilitação de requisições entre domínios
- **Jest** - Framework de testes

### Frontend (Vue.js)
- **Vue 3** - Framework JavaScript progressivo
- **Vuetify** - Biblioteca de componentes Material Design
- **Vue Router** - Roteamento SPA
- **Font Awesome** - Ícones
- **Axios** - Cliente HTTP para comunicação com o backend

##  Como executar

### Pré-requisitos
```bash
# Você vai precisar ter instalado:
node -v  # Node.js (versão 14 ou superior)
npm -v   # NPM (geralmente vem com o Node.js)
```

### 1. Clone o repositório
```bash
git clone <url-do-repositorio>
cd puma-challenge-code
```

### 2. Configure o backend
```bash
cd backend
npm install
npm start
```
O servidor vai rodar na porta 4000 - você deve ver a mensagem "server in port 4000" no terminal.

### 3. Configure o frontend (em outro terminal)
```bash
cd frontend
npm install
npm run serve
```
A aplicação estará disponível em `http://localhost:8080`

### 4. Comece a usar!
- Abra seu navegador em `http://localhost:8080`
- Digite um username do GitHub (ex: "octocat", "torvalds")
- Clique em "Favoritar" e veja a mágica acontecer! ✨

##  Executando os testes

```bash
cd backend
npm test
```

##  Estrutura do projeto

```
puma-challenge-code/
├── backend/                 # API Node.js
│   ├── app.js              # Servidor principal
│   ├── controller/         # Lógica de negócio
│   ├── router/             # Rotas da API
│   └── tests/              # Testes automatizados
└── frontend/               # Interface Vue.js
    ├── src/
    │   ├── components/     # Componentes reutilizáveis
    │   ├── views/          # Páginas da aplicação
    │   ├── services/       # Integração com APIs
    │   └── router/         # Configuração de rotas
    └── public/             # Arquivos estáticos
```

##  API Endpoints

- `POST /users/:name` - Adiciona usuário aos favoritos
- `GET /users/` - Lista todos os favoritos
- `DELETE /users/:username` - Remove usuário dos favoritos  
- `PATCH /users/:username/toggle-star` - Marca/desmarca estrela

##  Decisões técnicas

Optei por uma arquitetura simples e direta: uma API RESTful em Node.js que consome a API do GitHub e um frontend em Vue.js para a interface. O armazenamento é feito em memória (array) por simplicidade, mas numa aplicação real usaria um banco de dados.

A limitação de 5 favoritos foi proposital para simular um cenário real onde recursos são limitados. O sistema de estrelas adiciona uma camada extra de organização sem complicar demais a UX.

---

*Feito com ❤️ para o processo seletivo PUMA*


