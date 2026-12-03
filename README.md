<div align="center">
  <h1>🛒 Catálogo de Produtos</h1>
  <p>
    <strong>Aplicação web em Next.js e React Context API para cadastro e listagem de produtos.</strong>
  </p>

  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
</div>

---

## ✨ Sobre o Projeto

Projeto acadêmico desenvolvido para praticar roteamento com **Next.js** (Pages Router) e gerenciamento de estado global com **React Context API** (`ProdutosContext`), permitindo cadastrar produtos com nome e preço e visualizá-los em uma listagem compartilhada entre páginas.

---

## 🚀 Funcionalidades

- **Listagem de Produtos (`/`):** Exibe todos os produtos cadastrados com nome e preço formatado em reais (`R$`), além de estado vazio quando ainda não há itens.
- **Cadastro de Produto (`/novo-produto`):** Formulário controlado para informar nome e valor do produto, adicionando ao contexto global e redirecionando automaticamente para a página inicial.
- **Estado Compartilhado (`ProdutosContext`):** Envolve a aplicação em `_app.js` via `ProdutosProvider`, mantendo os produtos sincronizados durante a navegação.

---

## 📂 Estrutura do Projeto

```text
catalogo-produtos/
├── context/
│   └── ProdutosContext.js   # Contexto e hook customizado useProdutos()
└── pages/
    ├── _app.js              # Provider global da aplicação
    ├── index.js             # Página inicial com listagem de produtos
    └── novo-produto.js      # Formulário de cadastro de novos produtos
```

---

## 👤 Autor

Desenvolvido por **André Contarelli Lima** — [GitHub](https://github.com/AndreContarelli) · [LinkedIn](https://www.linkedin.com/in/andrecontarelli)
