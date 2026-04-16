[portfolio_ivanildo.html](https://github.com/user-attachments/files/26803192/portfolio_ivanildo.html)

<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Portfólio | José Ivanildo Lopes Leal</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg: #0d0f14;
      --surface: #161920;
      --card: #1e2229;
      --border: rgba(255,255,255,0.07);
      --accent: #c9a84c;
      --accent2: #e8c97a;
      --text: #f0ede6;
      --muted: #8a8880;
      --dim: #5a5855;
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: 'DM Sans', sans-serif;
      font-weight: 300;
      line-height: 1.7;
      overflow-x: hidden;
    }

    /* ── NAV ── */
    nav {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 1.2rem 3rem;
      background: rgba(13,15,20,0.85);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
    }

    .logo {
      font-family: 'Playfair Display', serif;
      font-size: 1.1rem;
      color: var(--accent);
      letter-spacing: 0.04em;
    }

    nav ul { list-style: none; display: flex; gap: 2rem; }
    nav ul a {
      text-decoration: none;
      color: var(--muted);
      font-size: 0.85rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      transition: color 0.2s;
    }
    nav ul a:hover { color: var(--accent); }

    /* ── HERO ── */
    .hero {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 8rem 3rem 4rem;
      position: relative;
      overflow: hidden;
    }

    .hero::before {
      content: '';
      position: absolute;
      top: -200px; right: -200px;
      width: 600px; height: 600px;
      background: radial-gradient(circle, rgba(201,168,76,0.08) 0%, transparent 70%);
      pointer-events: none;
    }

    .hero-eyebrow {
      font-size: 0.75rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 1.5rem;
      display: flex;
      align-items: center;
      gap: 0.8rem;
    }
    .hero-eyebrow::before {
      content: '';
      display: inline-block;
      width: 2rem; height: 1px;
      background: var(--accent);
    }

    h1 {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2.8rem, 7vw, 5.5rem);
      font-weight: 700;
      line-height: 1.05;
      letter-spacing: -0.02em;
      max-width: 800px;
      margin-bottom: 1.5rem;
    }

    h1 em {
      font-style: italic;
      color: var(--accent);
    }

    .hero-desc {
      max-width: 540px;
      color: var(--muted);
      font-size: 1rem;
      margin-bottom: 3rem;
      line-height: 1.8;
    }

    .hero-ctas {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .btn-primary {
      display: inline-block;
      padding: 0.85rem 2rem;
      background: var(--accent);
      color: #0d0f14;
      font-family: 'DM Sans', sans-serif;
      font-weight: 500;
      font-size: 0.85rem;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      text-decoration: none;
      border-radius: 2px;
      transition: background 0.2s, transform 0.15s;
    }
    .btn-primary:hover { background: var(--accent2); transform: translateY(-2px); }

    .btn-outline {
      display: inline-block;
      padding: 0.85rem 2rem;
      border: 1px solid var(--border);
      color: var(--muted);
      font-family: 'DM Sans', sans-serif;
      font-weight: 400;
      font-size: 0.85rem;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      text-decoration: none;
      border-radius: 2px;
      transition: border-color 0.2s, color 0.2s;
    }
    .btn-outline:hover { border-color: var(--accent); color: var(--accent); }

    /* ── DIVIDER ── */
    .divider {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
      padding: 2.5rem 3rem;
      gap: 2rem;
    }

    .stat { text-align: center; }
    .stat-num {
      font-family: 'Playfair Display', serif;
      font-size: 2.5rem;
      color: var(--accent);
      display: block;
      line-height: 1;
    }
    .stat-label {
      font-size: 0.75rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--dim);
      margin-top: 0.4rem;
      display: block;
    }

    /* ── SECTIONS ── */
    section { padding: 6rem 3rem; }
    .section-label {
      font-size: 0.7rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 1rem;
      display: flex;
      align-items: center;
      gap: 0.8rem;
    }
    .section-label::after {
      content: '';
      flex: 1;
      max-width: 3rem;
      height: 1px;
      background: var(--accent);
    }

    h2 {
      font-family: 'Playfair Display', serif;
      font-size: clamp(1.8rem, 4vw, 3rem);
      font-weight: 700;
      margin-bottom: 3rem;
      line-height: 1.15;
    }

    /* ── SOBRE ── */
    #sobre .sobre-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 4rem;
      align-items: start;
    }

    .sobre-text p {
      color: var(--muted);
      margin-bottom: 1.2rem;
      font-size: 0.95rem;
    }

    .sobre-aside {
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    .skill-row {
      display: flex;
      flex-direction: column;
      gap: 0.3rem;
    }
    .skill-label {
      font-size: 0.75rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--dim);
      display: flex;
      justify-content: space-between;
    }
    .skill-label span { color: var(--accent); }
    .skill-bar {
      height: 2px;
      background: var(--border);
      border-radius: 999px;
      overflow: hidden;
    }
    .skill-fill {
      height: 100%;
      background: linear-gradient(90deg, var(--accent), var(--accent2));
      border-radius: 999px;
      transform-origin: left;
      animation: grow 1.2s ease forwards;
    }
    @keyframes grow { from { transform: scaleX(0); } to { transform: scaleX(1); } }

    /* ── PROJETOS ── */
    #projetos { background: var(--surface); }

    .projetos-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
      gap: 1.5rem;
    }

    .card-projeto {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 4px;
      padding: 2rem;
      transition: border-color 0.25s, transform 0.25s;
      cursor: pointer;
      text-decoration: none;
      color: inherit;
      display: block;
    }
    .card-projeto:hover {
      border-color: rgba(201,168,76,0.4);
      transform: translateY(-4px);
    }

    .card-tag {
      display: inline-block;
      font-size: 0.65rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--accent);
      border: 1px solid rgba(201,168,76,0.3);
      padding: 0.2rem 0.6rem;
      border-radius: 2px;
      margin-bottom: 1.2rem;
    }

    .card-titulo {
      font-family: 'Playfair Display', serif;
      font-size: 1.25rem;
      margin-bottom: 0.8rem;
      line-height: 1.3;
    }

    .card-desc {
      color: var(--muted);
      font-size: 0.875rem;
      line-height: 1.7;
      margin-bottom: 1.5rem;
    }

    .card-techs {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
    }

    .tech-badge {
      font-size: 0.7rem;
      letter-spacing: 0.06em;
      background: rgba(255,255,255,0.05);
      color: var(--muted);
      padding: 0.2rem 0.6rem;
      border-radius: 2px;
    }

    .card-arrow {
      float: right;
      font-size: 1.2rem;
      color: var(--dim);
      transition: color 0.2s, transform 0.2s;
    }
    .card-projeto:hover .card-arrow {
      color: var(--accent);
      transform: translate(3px, -3px);
    }

    /* ── FOOTER ── */
    footer {
      border-top: 1px solid var(--border);
      padding: 2.5rem 3rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }

    footer p {
      font-size: 0.8rem;
      color: var(--dim);
    }

    .footer-links {
      display: flex;
      gap: 1.5rem;
    }
    .footer-links a {
      font-size: 0.75rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--dim);
      text-decoration: none;
      transition: color 0.2s;
    }
    .footer-links a:hover { color: var(--accent); }

    /* ── RESPONSIVO ── */
    @media (max-width: 768px) {
      nav { padding: 1rem 1.5rem; }
      nav ul { gap: 1.2rem; }
      .hero, section { padding-left: 1.5rem; padding-right: 1.5rem; }
      .divider { padding: 2rem 1.5rem; grid-template-columns: 1fr; gap: 1.5rem; }
      #sobre .sobre-grid { grid-template-columns: 1fr; gap: 2rem; }
      footer { padding: 2rem 1.5rem; flex-direction: column; align-items: flex-start; }
    }
  </style>
</head>
<body>

  <nav>
    <div class="logo">IL</div>
    <ul>
      <li><a href="#sobre">Sobre</a></li>
      <li><a href="#projetos">Projetos</a></li>
    </ul>
  </nav>

  <!-- HERO -->
  <div class="hero">
    <p class="hero-eyebrow">Portfólio Profissional</p>
    <h1>José <em>Ivanildo</em><br>Lopes Leal</h1>
    <p class="hero-desc">
      Motorista concursado em transição para a tecnologia. Graduando em Sistemas para Internet na UESPI — unindo disciplina do serviço público com a inovação do desenvolvimento web.
    </p>
    <div class="hero-ctas">
      <a href="#projetos" class="btn-primary">Ver projetos</a>
      <a href="#sobre" class="btn-outline">Sobre mim</a>
    </div>
  </div>

  <div class="divider">
    <div class="stat">
      <span class="stat-num">3+</span>
      <span class="stat-label">Projetos acadêmicos</span>
    </div>
    <div class="stat">
      <span class="stat-num">SI</span>
      <span class="stat-label">Sistemas para Internet</span>
    </div>
    <div class="stat">
      <span class="stat-num">UESPI</span>
      <span class="stat-label">Universidade</span>
    </div>
  </div>

  <!-- SOBRE -->
  <section id="sobre">
    <p class="section-label">Quem sou eu</p>
    <h2>Profissional em<br>transição de carreira</h2>
    <div class="sobre-grid">
      <div class="sobre-text">
        <p>
          Com entusiasmo e sede de novas experiências, busco unir minha responsabilidade profissional atual com as infinitas possibilidades da tecnologia.
        </p>
        <p>
          Minha transição para a área de TI é impulsionada pela vontade de oferecer sempre o meu melhor, crescendo junto com o empregador por meio da inovação.
        </p>
        <p>
          No curso de Sistemas para Internet na UESPI, tenho explorado como a tecnologia pode otimizar processos e criar soluções acessíveis — aplicando a lógica e a disciplina do serviço público para construir aplicações web focadas na experiência do usuário.
        </p>
      </div>
      <div class="sobre-aside">
        <div class="skill-row">
          <div class="skill-label">HTML / CSS <span>85%</span></div>
          <div class="skill-bar"><div class="skill-fill" style="width:85%"></div></div>
        </div>
        <div class="skill-row">
          <div class="skill-label">JavaScript <span>65%</span></div>
          <div class="skill-bar"><div class="skill-fill" style="width:65%"></div></div>
        </div>
        <div class="skill-row">
          <div class="skill-label">React <span>55%</span></div>
          <div class="skill-bar"><div class="skill-fill" style="width:55%"></div></div>
        </div>
        <div class="skill-row">
          <div class="skill-label">Prototipagem UI <span>70%</span></div>
          <div class="skill-bar"><div class="skill-fill" style="width:70%"></div></div>
        </div>
        <div class="skill-row">
          <div class="skill-label">Documentação ABNT <span>80%</span></div>
          <div class="skill-bar"><div class="skill-fill" style="width:80%"></div></div>
        </div>
      </div>
    </div>
  </section>

  <!-- PROJETOS -->
  <section id="projetos">
    <p class="section-label">Trabalhos</p>
    <h2>Projetos desenvolvidos</h2>
    <div class="projetos-grid" id="lista-projetos"></div>
  </section>

  <footer>
    <p>&copy; 2026 — José Ivanildo Lopes Leal</p>
    <div class="footer-links">
      <a href="#sobre">Sobre</a>
      <a href="#projetos">Projetos</a>
    </div>
  </footer>

  <script>
    const projetos = [
      {
        tag: "Desenvolvimento Front-end",
        titulo: "Portfólio Pessoal",
        descricao: "Este portfólio — desenvolvido com HTML, CSS e JavaScript puro, com deploy via GitHub Pages e Vercel.",
        techs: ["HTML", "CSS", "JavaScript", "Vercel", "GitHub"],
        link: "#"
      }
    ];

    const container = document.getElementById("lista-projetos");

    projetos.forEach(p => {
      const a = document.createElement("a");
      a.href = p.link;
      a.className = "card-projeto";

      a.innerHTML = `
        <span class="card-arrow">↗</span>
        <span class="card-tag">${p.tag}</span>
        <h3 class="card-titulo">${p.titulo}</h3>
        <p class="card-desc">${p.descricao}</p>
        <div class="card-techs">
          ${p.techs.map(t => `<span class="tech-badge">${t}</span>`).join("")}
        </div>
      `;

      container.appendChild(a);
    });
  </script>
</body>
</html>
