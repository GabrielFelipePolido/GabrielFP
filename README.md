# GabrielFP
const express = require('express');
const sqlite3 = require('sqlite3').verbose();
const path = require('path');

const app = express();
const PORT = 3000;

// Middleware para interpretar JSON e servir arquivos estáticos
app.use(express.json());
app.use(express.static(path.join(__dirname, 'public')));

// Conexão e criação do Banco de Dados SQLite
const db = new sqlite3.Database('./blog.db', (err) => {
  if (err) {
    console.error('Erro ao conectar ao banco de dados:', err.message);
  } else {
    console.log('Conectado ao banco de dados SQLite.');
  }
});

// Criação da tabela de artigos
db.serialize(() => {
  db.run(`
    CREATE TABLE IF NOT EXISTS posts (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      titulo TEXT NOT NULL,
      categoria TEXT NOT NULL,
      autor TEXT NOT NULL,
      resumo TEXT NOT NULL,
      conteudo TEXT NOT NULL,
      data_publicacao DATETIME DEFAULT CURRENT_TIMESTAMP
    )
  `);

  // Insere artigos iniciais apenas se a tabela estiver vazia
  db.get('SELECT COUNT(*) AS count FROM posts', (err, row) => {
    if (row && row.count === 0) {
      const stmt = db.prepare(`
        INSERT INTO posts (titulo, categoria, autor, resumo, conteudo)
        VALUES (?, ?, ?, ?, ?)
      `);
     
      stmt.run(
        'Guia Rápido: Flexbox vs CSS Grid na Prática',
        'Tutorial',
        'Admin',
        'Entenda de uma vez por todas quando usar Flexbox ou Grid para construir layouts responsivos sem dor de cabeça.',
        'Construir layouts modernos na web ficou muito mais simples com a chegada do Flexbox e do CSS Grid.\n\nA regra de ouro é simples: use Flexbox para alinhamentos unidimensionais (uma linha OU uma coluna, como menus de navegação e alinhamento de botões). Use CSS Grid para layouts bidimensionais (linhas E colunas simultaneamente, como a estrutura principal de uma página ou galerias de cards).\n\nExperimente combinar os dois: crie a grade principal da página com Grid e alinhe os itens internos de cada card com Flexbox!'
      );

      stmt.run(
        'Por que aprender SQL continua essencial em 2026?',
        'Artigo',
        'Admin',
        'Mesmo com o avanço de bancos NoSQL e ORMs modernos, dominar consultas SQL puras diferencia bons desenvolvedores.',
        'Muitos iniciantes pulam o aprendizado de SQL puro para ir direto aos ORMs (como Prisma ou Sequelize). Embora essas ferramentas acelerem o desenvolvimento, entender como o banco de dados relacional funciona por baixo dos panos evita gargalos graves de performance.\n\nSaber escrever JOINs eficientes, criar índices adequados e estruturar tabelas normalizadas garante que sua aplicação escale com segurança e velocidade.'
      );

      stmt.finalize();
    }
  });
});

// ROTAS DA API

// 1. Listar todos os artigos (mais recentes primeiro)
app.get('/api/posts', (req, res) => {
  db.all('SELECT * FROM posts ORDER BY data_publicacao DESC', [], (err, rows) => {
    if (err) return res.status(500).json({ erro: err.message });
    res.json(rows);
  });
});

// 2. Buscar um artigo específico pelo ID
app.get('/api/posts/:id', (req, res) => {
  const { id } = req.params;
  db.get('SELECT * FROM posts WHERE id = ?', [id], (err, row) => {
    if (err) return res.status(500).json({ erro: err.message });
    if (!row) return res.status(404).json({ erro: 'Artigo não encontrado.' });
    res.json(row);
  });
});

// 3. Criar uma nova publicação
app.post('/api/posts', (req, res) => {
  const { titulo, categoria, autor, resumo, conteudo } = req.body;

  if (!titulo || !categoria || !autor || !resumo || !conteudo) {
    return res.status(400).json({ erro: 'Todos os campos são obrigatórios.' });
  }

  const sql = `INSERT INTO posts (titulo, categoria, autor, resumo, conteudo) VALUES (?, ?, ?, ?, ?)`;
  db.run(sql, [titulo, categoria, autor, resumo, conteudo], function (err) {
    if (err) return res.status(500).json({ erro: err.message });
    res.status(201).json({
      id: this.lastID,
      mensagem: 'Publicação criada com sucesso!'
    });
  });
});

app.listen(PORT, () => {
  console.log(`Servidor rodando em http://localhost:${PORT}`);
});





<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DevLog | Blog de Tecnologia & Código</title>
  <link rel="stylesheet" href="style.css" />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500&display=swap" rel="stylesheet">
</head>
<body>
  <header class="navbar">
    <div class="container nav-content">
      <a href="#" class="logo" onclick="mostrarTela('home')">
        <span class="logo-tag">&lt;/&gt;</span> DevLog
      </a>
      <nav class="nav-links">
        <button class="btn-nav active" id="nav-home" onclick="mostrarTela('home')">Artigos</button>
        <button class="btn-primary" id="nav-novo" onclick="mostrarTela('novo')">+ Nova Publicação</button>
      </nav>
    </div>
  </header>

  <main class="container">
    <!-- TELA 1: PÁGINA INICIAL (LISTA DE ARTIGOS) -->
    <section id="tela-home">
      <div class="hero">
        <h1>Explorando código, arquitetura e boas práticas.</h1>
        <p>Tutoriais diretos ao ponto, dicas de carreira e anotações de desenvolvimento.</p>
      </div>

      <div class="filtros">
        <button class="filtro-btn active" onclick="filtrarPosts('Todos', this)">Todos</button>
        <button class="filtro-btn" onclick="filtrarPosts('Tutorial', this)">Tutoriais</button>
        <button class="filtro-btn" onclick="filtrarPosts('Artigo', this)">Artigos</button>
        <button class="filtro-btn" onclick="filtrarPosts('Dica', this)">Dicas</button>
        <button class="filtro-btn" onclick="filtrarPosts('Notícia', this)">Notícias</button>
      </div>

      <div id="lista-posts" class="posts-grid">
        <!-- Cards inseridos via JavaScript -->
      </div>
    </section>

    <!-- TELA 2: LEITURA COMPLETA DO ARTIGO -->
    <section id="tela-leitura" class="hidden">
      <button class="btn-voltar" onclick="mostrarTela('home')">← Voltar para todos os artigos</button>
      <article id="conteudo-artigo" class="artigo-completo">
        <!-- Conteúdo inserido via JavaScript -->
      </article>
    </section>

    <!-- TELA 3: FORMULÁRIO DE NOVA PUBLICAÇÃO -->
    <section id="tela-novo" class="hidden">
      <button class="btn-voltar" onclick="mostrarTela('home')">← Cancelar e voltar</button>
      <div class="form-card">
        <h2>Escrever Nova Publicação</h2>
        <p class="form-subtitle">Preencha os campos abaixo para publicar um novo conteúdo no blog.</p>
       
        <form id="form-post">
          <div class="form-group">
            <label for="titulo">Título do Artigo</label>
            <input type="text" id="titulo" placeholder="Ex: Introdução a APIs REST com Node.js" required />
          </div>

          <div class="form-row">
            <div class="form-group">
              <label for="categoria">Categoria</label>
              <select id="categoria" required>
                <option value="Tutorial">Tutorial</option>
                <option value="Artigo">Artigo</option>
                <option value="Dica">Dica</option>
                <option value="Notícia">Notícia</option>
              </select>
            </div>

            <div class="form-group">
              <label for="autor">Autor</label>
              <input type="text" id="autor" placeholder="Seu nome" required />
            </div>
          </div>

          <div class="form-group">
            <label for="resumo">Resumo (aparece na página inicial)</label>
            <input type="text" id="resumo" maxlength="160" placeholder="Uma breve descrição do que o leitor vai encontrar..." required />
          </div>

          <div class="form-group">
            <label for="conteudo">Conteúdo Completo</label>
            <textarea id="conteudo" rows="10" placeholder="Escreva seu artigo aqui..." required></textarea>
          </div>

          <button type="submit" class="btn-primary btn-submit">Publicar Artigo</button>
        </form>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container">
      <p>DevLog &copy; 2026 — Desenvolvido com HTML, CSS, JavaScript, Node.js e SQLite.</p>
    </div>
  </footer>

  <script src="app.js"></script>
</body>
</html>


:root {
  --bg: #f8fafc;
  --surface: #ffffff;
  --text-main: #0f172a;
  --text-muted: #475569;
  --primary: #2563eb;
  --primary-hover: #1d4ed8;
  --border: #e2e8f0;
  --badge-bg: #eff6ff;
  --badge-text: #1d4ed8;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Inter', sans-serif;
  background-color: var(--bg);
  color: var(--text-main);
  line-height: 1.6;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.container {
  width: 100%;
  max-width: 1000px;
  margin: 0 auto;
  padding: 0 1.25rem;
}

/* Navbar */
.navbar {
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  position: sticky;
  top: 0;
  z-index: 10;
}

.nav-content {
  height: 70px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  font-size: 1.35rem;
  font-weight: 700;
  color: var(--text-main);
  text-decoration: none;
  display: flex;
  align-items: center;
  gap: 0.4rem;
}

.logo-tag {
  font-family: 'JetBrains Mono', monospace;
  color: var(--primary);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.btn-nav {
  background: none;
  border: none;
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--text-muted);
  cursor: pointer;
  padding: 0.5rem 0.75rem;
}

.btn-nav.active, .btn-nav:hover {
  color: var(--primary);
}

.btn-primary {
  background: var(--primary);
  color: #fff;
  border: none;
  padding: 0.6rem 1.1rem;
  border-radius: 8px;
  font-weight: 500;
  font-size: 0.95rem;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-primary:hover {
  background: var(--primary-hover);
}

/* Main Content */
main {
  flex: 1;
  padding: 2.5rem 0;
}

.hidden {
  display: none !important;
}

/* Hero Section */
.hero {
  margin-bottom: 2rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid var(--border);
}

.hero h1 {
  font-size: 2rem;
  letter-spacing: -0.02em;
  margin-bottom: 0.5rem;
}

.hero p {
  color: var(--text-muted);
  font-size: 1.05rem;
}

/* Filtros */
.filtros {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
  margin-bottom: 2rem;
}

.filtro-btn {
  background: var(--surface);
  border: 1px solid var(--border);
  padding: 0.4rem 0.9rem;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 500;
  color: var(--text-muted);
  cursor: pointer;
  transition: all 0.2s;
}

.filtro-btn.active, .filtro-btn:hover {
  background: var(--text-main);
  color: #fff;
  border-color: var(--text-main);
}

/* Grid de Posts */
.posts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
}

.post-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  transition: transform 0.2s, box-shadow 0.2s;
  cursor: pointer;
}

.post-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.05);
}

.badge {
  display: inline-block;
  background: var(--badge-bg);
  color: var(--badge-text);
  font-size: 0.75rem;
  font-weight: 600;
  padding: 0.25rem 0.65rem;
  border-radius: 6px;
  margin-bottom: 0.75rem;
  width: fit-content;
}

.post-card h2 {
  font-size: 1.2rem;
  margin-bottom: 0.6rem;
  line-height: 1.35;
}

.post-card p {
  color: var(--text-muted);
  font-size: 0.92rem;
  margin-bottom: 1.25rem;
}

.post-meta {
  font-size: 0.8rem;
  color: #64748b;
  border-top: 1px solid var(--border);
  padding-top: 0.85rem;
  display: flex;
  justify-content: space-between;
}

/* Leitura Completa */
.btn-voltar {
  background: none;
  border: none;
  color: var(--primary);
  font-weight: 500;
  cursor: pointer;
  margin-bottom: 1.5rem;
  font-size: 0.95rem;
}

.artigo-completo {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 2.5rem;
}

.artigo-completo h1 {
  font-size: 2.1rem;
  line-height: 1.25;
  margin: 0.5rem 0 1rem;
}

.artigo-info {
  color: var(--text-muted);
  font-size: 0.9rem;
  padding-bottom: 1.5rem;
  margin-bottom: 1.5rem;
  border-bottom: 1px solid var(--border);
}

.artigo-corpo {
  font-size: 1.05rem;
  white-space: pre-line;
  color: #1e293b;
}

/* Formulário */
.form-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 2rem;
  max-width: 720px;
  margin: 0 auto;
}

.form-subtitle {
  color: var(--text-muted);
  margin-bottom: 1.5rem;
  font-size: 0.95rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-group {
  margin-bottom: 1.25rem;
}

.form-group label {
  display: block;
  font-weight: 500;
  margin-bottom: 0.4rem;
  font-size: 0.9rem;
}

.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 0.7rem 0.9rem;
  border: 1px solid var(--border);
  border-radius: 8px;
  font-family: inherit;
  font-size: 0.95rem;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--primary);
}

.btn-submit {
  width: 100%;
  padding: 0.85rem;
  font-size: 1rem;
}

/* Footer */
.footer {
  background: var(--surface);
  border-top: 1px solid var(--border);
  padding: 1.5rem 0;
  text-align: center;
  color: var(--text-muted);
  font-size: 0.85rem;
}

/* Responsividade */
@media (max-width: 640px) {
  .hero h1 { font-size: 1.5rem; }
  .form-row { grid-template-columns: 1fr; }
  .artigo-completo { padding: 1.5rem; }
  .artigo-completo h1 { font-size: 1.6rem; }
}


let todosOsPosts = [];

// Inicializa carregando os posts
document.addEventListener('DOMContentLoaded', () => {
  carregarPosts();
});

// Alterna entre as telas (home, leitura, novo)
function mostrarTela(tela) {
  document.getElementById('tela-home').classList.add('hidden');
  document.getElementById('tela-leitura').classList.add('hidden');
  document.getElementById('tela-novo').classList.add('hidden');

  document.getElementById('nav-home').classList.remove('active');

  if (tela === 'home') {
    document.getElementById('tela-home').classList.remove('hidden');
    document.getElementById('nav-home').classList.add('active');
    carregarPosts();
  } else if (tela === 'leitura') {
    document.getElementById('tela-leitura').classList.remove('hidden');
  } else if (tela === 'novo') {
    document.getElementById('tela-novo').classList.remove('hidden');
  }
}

// Busca os artigos na API
async function carregarPosts() {
  try {
    const resposta = await fetch('/api/posts');
    todosOsPosts = await resposta.json();
    renderizarPosts(todosOsPosts);
  } catch (erro) {
    console.error('Erro ao carregar artigos:', erro);
  }
}

// Renderiza os cards na tela inicial
function renderizarPosts(posts) {
  const container = document.getElementById('lista-posts');
  container.innerHTML = '';

  if (posts.length === 0) {
    container.innerHTML = '<p>Nenhuma publicação encontrada nesta categoria.</p>';
    return;
  }

  posts.forEach((post) => {
    const dataFormatada = new Date(post.data_publicacao).toLocaleDateString('pt-BR');
    const card = document.createElement('div');
    card.className = 'post-card';
    card.onclick = () => abrirArtigo(post.id);

    card.innerHTML = `
      <div>
        <span class="badge">${post.categoria}</span>
        <h2>${post.titulo}</h2>
        <p>${post.resumo}</p>
      </div>
      <div class="post-meta">
        <span>Por ${post.autor}</span>
        <span>${dataFormatada}</span>
      </div>
    `;
    container.appendChild(card);
  });
}

// Filtra os posts por categoria
function filtrarPosts(categoria, botao) {
  document.querySelectorAll('.filtro-btn').forEach((btn) => btn.classList.remove('active'));
  botao.classList.add('active');

  if (categoria === 'Todos') {
    renderizarPosts(todosOsPosts);
  } else {
    const filtrados = todosOsPosts.filter((p) => p.categoria === categoria);
    renderizarPosts(filtrados);
  }
}

// Abre o conteúdo completo de um artigo
async function abrirArtigo(id) {
  try {
    const resposta = await fetch(`/api/posts/${id}`);
    const post = await resposta.json();
    const dataFormatada = new Date(post.data_publicacao).toLocaleDateString('pt-BR');

    const container = document.getElementById('conteudo-artigo');
    container.innerHTML = `
      <span class="badge">${post.categoria}</span>
      <h1>${post.titulo}</h1>
      <div class="artigo-info">
        Publicado por <strong>${post.autor}</strong> em ${dataFormatada}
      </div>
      <div class="artigo-corpo">${post.conteudo}</div>
    `;

    mostrarTela('leitura');
    window.scrollTo(0, 0);
  } catch (erro) {
    alert('Erro ao abrir o artigo.');
  }
}

// Envia o formulário de nova publicação
document.getElementById('form-post').addEventListener('submit', async (e) => {
  e.preventDefault();

  const novoPost = {
    titulo: document.getElementById('titulo').value,
    categoria: document.getElementById('categoria').value,
    autor: document.getElementById('autor').value,
    resumo: document.getElementById('resumo').value,
    conteudo: document.getElementById('conteudo').value,
  };

  try {
    const resposta = await fetch('/api/posts', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(novoPost),
    });

    if (resposta.ok) {
      document.getElementById('form-post').reset();
      mostrarTela('home');
    } else {
      alert('Erro ao salvar publicação.');
    }
  } catch (erro) {
    console.error('Erro na requisição:', erro);
  }
});
