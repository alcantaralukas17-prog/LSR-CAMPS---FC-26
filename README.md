<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>FC 26 Pro Clubs — Campeonatos Oficiais da Comunidade</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800;900&family=Rajdhani:wght@600;700&display=swap" rel="stylesheet">
  <style>
    /* ========== Design System ==========*/
    :root {
      --bg-0: #070a12;      /* fundo base */
      --bg-1: #0b1224;      /* cartão */
      --bg-2: #0f1630;      /* contraste escuro */
      --ink:  #e8eefc;      /* texto principal */
      --muted:#b6c2e1;      /* texto secundário */
      --accent: #00e1ff;    /* ciano neon */
      --accent-2: #3aff8b;  /* verde neon */
      --warning: #ffd33d;   
      --stroke: #1d2a4a;
      --glow-a: rgba(0,225,255,.35);
      --glow-b: rgba(58,255,139,.35);
      --radius: 18px;
      --shadow-1: 0 10px 30px rgba(0,0,0,.45);
      --shadow-2: 0 30px 80px rgba(0,0,0,.55);
    }

    * { box-sizing: border-box; }
    html, body { height: 100%; }
    body {
      margin: 0;
      font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, Arial;
      color: var(--ink);
      background: var(--bg-0);
      overflow-x: hidden;
    }

    /* Animated background (mesh + field lines) */
    .bg {
      position: fixed; inset: 0; z-index: -2;
      background:
        radial-gradient(800px 400px at 10% 20%, #13235a 0%, transparent 60%),
        radial-gradient(700px 500px at 90% 10%, #0d2a3a 0%, transparent 60%),
        radial-gradient(600px 400px at 50% 90%, #122160 0%, transparent 60%),
        linear-gradient(180deg, #060913 0%, #0a1020 100%);
      filter: saturate(1.1);
      animation: hue 18s linear infinite;
    }
    .pitch-lines {
      position: fixed; inset: 0; z-index: -1;
      background:
        /* linhas horizontais */ repeating-linear-gradient(
          to bottom,
          transparent 0 46px,
          rgba(255,255,255,.06) 46px 47px,
          transparent 47px 94px
        ),
        /* círculo central */ radial-gradient(200px 200px at 50% 50%, rgba(255,255,255,.06) 0 2px, transparent 2px 100%),
        /* linha do meio-campo */ linear-gradient(to right, transparent 0 49.6%, rgba(255,255,255,.08) 49.6% 50.4%, transparent 50.4% 100%);
      mask: radial-gradient(1200px 600px at 50% 20%, rgba(0,0,0,.85), rgba(0,0,0,.2));
    }
    @keyframes hue { 0% { filter:hue-rotate(0deg);} 100%{filter:hue-rotate(360deg);} }

    /* Layout */
    .container { width: min(1180px, 92vw); margin: 0 auto; }
    header.nav {
      position: sticky; top: 0; z-index: 40;
      backdrop-filter: blur(10px);
      background: linear-gradient(180deg, rgba(10,16,32,.85), rgba(10,16,32,.45));
      border-bottom: 1px solid var(--stroke);
    }
    .nav-inner { display: flex; align-items: center; justify-content: space-between; gap: 16px; padding: 14px 10px; }
    .brand { display:flex; align-items:center; gap:12px; text-decoration:none; color:var(--ink);}
    .brand-logo { width: 40px; height: 40px; border-radius:12px; background: radial-gradient(circle at 30% 30%, var(--accent), var(--accent-2)); box-shadow: 0 0 0 2px rgba(255,255,255,.05), 0 0 40px var(--glow-a) inset; position:relative; }
    .brand-logo:after{content:""; position:absolute; inset:8px; border-radius:50%; border:2px solid rgba(255,255,255,.35);} /* bola estilizada */
    .brand-name { font-family: Rajdhani, Inter, sans-serif; font-weight: 700; font-size: 20px; letter-spacing:.8px; }

    .nav-links { display:flex; gap: 18px; align-items:center; }
    .nav-links a { color: var(--muted); text-decoration:none; font-size: 14px; padding: 8px 10px; border-radius: 10px; transition: .2s; }
    .nav-links a:hover { color: var(--ink); background: rgba(255,255,255,.05); }

    .btn { display:inline-flex; align-items:center; gap:10px; padding: 12px 18px; border-radius: 14px; text-decoration:none; color:#02141a; font-weight:700; background: linear-gradient(90deg, var(--accent), var(--accent-2)); box-shadow: 0 20px 40px var(--glow-a); transition:.25s; }
    .btn:hover{ transform: translateY(-1px); box-shadow: 0 30px 60px var(--glow-a); }
    .btn-outline{ background: transparent; color: var(--ink); border:1px solid var(--stroke); box-shadow:none; }
    .btn-outline:hover{ border-color: rgba(255,255,255,.25); }

    /* Hero */
    .hero { position: relative; padding: 64px 0 24px; }
    .hero-grid { display:grid; grid-template-columns: 1.2fr 1fr; gap: 36px; align-items:center; }
    .eyebrow { display:inline-flex; align-items:center; gap:8px; font-size:12px; color:var(--muted); background: rgba(255,255,255,.05); padding:6px 10px; border:1px solid var(--stroke); border-radius: 999px; }
    .h1 { font-family: Rajdhani, Inter, sans-serif; font-size: clamp(36px, 6vw, 64px); line-height: 1.02; margin: 14px 0 10px; letter-spacing:.5px; }
    .sub { font-size: clamp(16px, 2.1vw, 18px); color: var(--muted); max-width: 60ch; }
    .cta-row { margin-top: 26px; display:flex; gap: 12px; flex-wrap:wrap; }
    .badges { margin-top: 22px; display:flex; gap: 14px; flex-wrap:wrap; }
    .badge { display:inline-flex; align-items:center; gap:8px; padding:8px 12px; border-radius:12px; border:1px solid var(--stroke); background: linear-gradient(180deg, rgba(19,26,51,.9), rgba(15,22,47,.65)); color:var(--muted); font-size: 13px; }

    /* Hero Visual */
    .visual { position: relative; width: 100%; aspect-ratio: 1 / 1; border-radius: var(--radius); background: radial-gradient(60% 60% at 50% 40%, rgba(0,225,255,.2), transparent 60%), linear-gradient(180deg, var(--bg-2), #0b132a); border:1px solid var(--stroke); box-shadow: var(--shadow-2); overflow:hidden; }
    .ring { position:absolute; inset: 14% 14% auto 14%; height: 72%; border-radius: 50%; border: 1px dashed rgba(255,255,255,.18); filter: drop-shadow(0 0 22px rgba(0,225,255,.25)); }
    .ring:nth-child(2){ inset: 10% 10% auto 10%; height: 80%; opacity:.5; }
    .glow { position:absolute; width: 380px; height: 380px; background: radial-gradient(circle, rgba(0,225,255,.25), transparent 60%); top: 10%; left:-8%; filter: blur(10px); }
    .ball3d { position:absolute; inset: auto 0 12% 0; margin:auto; width:min(55%, 320px); aspect-ratio:1; border-radius:50%; background: radial-gradient(circle at 35% 30%, #ffffff 0 30%, #c9d6e8 31% 60%, #a3b2cc 61% 70%, #7382a1 71% 100%); border: 6px solid rgba(255,255,255,.06); box-shadow: inset 0 0 0 2px rgba(0,0,0,.15), 0 10px 80px rgba(0,225,255,.12);
      mask: radial-gradient(circle at 50% 50%, black 60%, rgba(0,0,0,.85) 100%);
      animation: float 4.8s ease-in-out infinite; }
    .ball-pattern { position:absolute; inset: auto 0 12% 0; margin:auto; width:min(55%, 320px); aspect-ratio:1; border-radius:50%; -webkit-mask: radial-gradient(circle at 50% 50%, #000 60%, transparent 62%); mask: radial-gradient(circle at 50% 50%, #000 60%, transparent 62%); pointer-events:none; }
    .ball-pattern svg { width:100%; height:100%; filter: drop-shadow(0 0 1px rgba(0,0,0,.6)); animation: spin 18s linear infinite; }
    @keyframes spin { from{ transform: rotate(0deg);} to{ transform: rotate(360deg);} }
    @keyframes float { 0%,100%{ transform: translateY(0);} 50%{ transform: translateY(-10px);} }

    /* Sections */
    section { padding: 72px 0; position:relative; }
    .section-title { font-family: Rajdhani, Inter, sans-serif; font-size: clamp(26px, 4.2vw, 42px); margin: 0 0 10px; }
    .section-sub { color: var(--muted); max-width: 70ch; }

    .features { display:grid; grid-template-columns: repeat(3, 1fr); gap: 18px; margin-top: 26px; }
    .feature { background: linear-gradient(180deg, rgba(18,26,60,.9), rgba(10,16,32,.9)); border:1px solid var(--stroke); border-radius: var(--radius); padding: 22px; box-shadow: var(--shadow-1); position:relative; overflow:hidden; transition: .25s; }
    .feature:hover{ transform: translateY(-4px); box-shadow: 0 24px 70px rgba(0,225,255,.15); }
    .feature .icon { width: 28px; height: 28px; display:grid; place-items:center; border-radius:10px; background: radial-gradient(circle at 30% 30%, var(--accent), var(--accent-2)); box-shadow: inset 0 0 0 2px rgba(255,255,255,.1); margin-bottom: 10px; }
    .feature h3 { margin: 8px 0 6px; font-size: 18px; }
    .feature p { margin: 0; color: var(--muted); font-size: 14px; }

    .grid-4 { display:grid; grid-template-columns: repeat(4, 1fr); gap: 18px; margin-top: 28px; }
    .card { background: linear-gradient(180deg, rgba(18,26,60,.9), rgba(10,16,32,.9)); border:1px solid var(--stroke); border-radius: var(--radius); padding: 20px; box-shadow: var(--shadow-1); transition:.25s; position:relative; overflow:hidden; }
    .card:hover{ transform: translateY(-6px); box-shadow: 0 30px 80px rgba(58,255,139,.16); }
    .card h4 { margin: 8px 0 6px; font-size: 18px; }
    .card p { margin: 0; color: var(--muted); font-size: 14px; }

    .prize { display:grid; grid-template-columns: 1.2fr .8fr; gap: 22px; align-items: center; margin-top: 26px; }
    .prize .panel { background: linear-gradient(180deg, rgba(18,26,60,.9), rgba(10,16,32,.9)); border:1px solid var(--stroke); border-radius: var(--radius); padding: 22px; box-shadow: var(--shadow-1); }
    .money { font-family: Rajdhani, Inter, sans-serif; font-size: clamp(30px, 6vw, 54px); letter-spacing: .5px; }
    .note { color: var(--muted); font-size: 14px; }

    /* Steps */
    .steps { display:grid; grid-template-columns: repeat(3,1fr); gap: 16px; margin-top: 20px; }
    .step { background: linear-gradient(180deg, rgba(18,26,60,.9), rgba(10,16,32,.9)); border:1px solid var(--stroke); border-radius: var(--radius); padding: 18px; }
    .step strong{ display:block; margin-bottom:6px; font-family: Rajdhani; font-size:18px; }

    /* Callout */
    .callout { margin-top: 30px; display:flex; flex-wrap:wrap; gap:12px; align-items:center; justify-content: space-between; border:1px dashed rgba(255,255,255,.16); border-radius: var(--radius); padding: 16px; background: linear-gradient(180deg, rgba(0,225,255,.08), rgba(58,255,139,.06)); }

    /* Footer */
    footer { padding: 30px 0 50px; border-top:1px solid var(--stroke); color: var(--muted); font-size: 14px; }

    /* Reveal on scroll */
    .reveal { opacity: 0; transform: translateY(12px); transition: .6s ease; }
    .reveal.in { opacity: 1; transform: none; }

    /* Responsive */
    @media (max-width: 980px) {
      .hero-grid { grid-template-columns: 1fr; }
      .visual { order: -1; }
      .features { grid-template-columns: 1fr 1fr; }
      .grid-4 { grid-template-columns: 1fr 1fr; }
      .prize { grid-template-columns: 1fr; }
      .steps { grid-template-columns: 1fr; }
    }
    @media (max-width: 520px) {
      .nav-links { display:none; }
      .h1 { font-size: 34px; }
    }
  </style>
</head>
<body>
  <div class="bg"></div>
  <div class="pitch-lines" aria-hidden="true"></div>

  <header class="nav">
    <div class="container nav-inner">
      <a class="brand" href="#top" aria-label="FC26 homepage">
        <span class="brand-logo" aria-hidden="true"></span>
        <span class="brand-name">FC26 Pro Clubs</span>
      </a>
      <nav class="nav-links" aria-label="principal">
        <a href="#sobre">Sobre</a>
        <a href="#torneios">Torneios</a>
        <a href="#premiacao">Premiação</a>
        <a href="#inscricao">Como participar</a>
      </nav>
      <a class="btn" href="https://chat.whatsapp.com/KS9mmpvO115EVPGs0mMg2t" target="_blank" rel="noopener" aria-label="Entrar no grupo do WhatsApp">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><path d="M21 12c0 4.97-4.03 9-9 9a8.96 8.96 0 0 1-4.59-1.25L3 21l1.24-4.41A9 9 0 1 1 21 12Z" stroke="#02141a" stroke-opacity=".25"/><path d="M16.63 14.7c-.23.65-1.13 1.2-1.8 1.36-.47.11-1.08.2-3.14-.65-2.64-1.09-4.34-3.76-4.47-3.93-.13-.17-1.07-1.42-1.07-2.7 0-1.27.68-1.9.92-2.17.23-.26.5-.33.66-.33h.48c.15 0 .36-.06.56.43.2.5.69 1.73.75 1.86.06.13.09.28 0 .45-.09.17-.14.28-.28.44-.14.16-.29.35-.41.47-.14.14-.29.3-.12.57.17.26.75 1.22 1.62 1.98 1.12.99 2.06 1.29 2.36 1.44.3.15.47.13.65-.08.18-.21.75-.88.95-1.18.2-.3.41-.25.68-.15.26.1 1.65.78 1.93.92.28.14.47.21.54.33.07.11.07.67-.16 1.32Z" fill="#02141a"/></svg>
        Entrar no grupo
      </a>
    </div>
  </header>

  <main id="top" class="container">
    <!-- Hero -->
    <section class="hero">
      <div class="hero-grid">
        <div>
          <span class="eyebrow">Campeonatos da comunidade • FC 26</span>
          <h1 class="h1">Pro Clubs em outro patamar: organização profissional, transmissão e premiação real.</h1>
          <p class="sub">Do kickoff da pré-temporada às finais narradas ao vivo no YouTube: experiência de elite para clubes que jogam sério. Estrutura, calendário e suporte pensados para performance.</p>
          <div class="cta-row">
            <a class="btn" href="https://chat.whatsapp.com/KS9mmpvO115EVPGs0mMg2t" target="_blank" rel="noopener">Entrar no grupo</a>
            <a class="btn btn-outline" href="#sobre">Saiba mais</a>
          </div>
          <div class="badges">
            <span class="badge"><span class="ic" aria-hidden="true">🏆</span> Gestão de alto nível</span>
            <span class="badge"><span class="ic" aria-hidden="true">🎮</span> Foco total em gameplay</span>
            <span class="badge"><span class="ic" aria-hidden="true">📺</span> Finais com transmissão</span>
          </div>
        </div>
        <div class="visual" aria-hidden="true">
          <div class="ring"></div>
          <div class="ring"></div>
          <div class="glow"></div>
          <div class="ball3d"></div>
          <div class="ball-pattern">
            <!-- Padrão estilizado de bola (pentágonos/hexágonos simplificados) -->
            <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
              <defs>
                <filter id="s" x="-20%" y="-20%" width="140%" height="140%">
                  <feDropShadow dx="0" dy="1" stdDeviation="1.2" flood-color="#000" flood-opacity="0.45"/>
                </filter>
              </defs>
              <g fill="#111c33" filter="url(#s)">
                <polygon points="50,20 62,32 58,48 42,48 38,32"/>
                <polygon points="22,38 36,34 40,50 30,62 16,52"/>
                <polygon points="78,38 84,52 70,62 60,50 64,34"/>
                <polygon points="30,70 44,58 56,58 70,70 50,82"/>
              </g>
            </svg>
          </div>
        </div>
      </div>
    </section>

    <!-- Sobre -->
    <section id="sobre">
      <h2 class="section-title">Por que jogar nossos campeonatos</h2>
      <p class="section-sub">Projeto desenhado para elevar o nível competitivo do Pro Clubs: calendário inteligente, arbitragem dedicada, comunicação clara e broadcast com identidade visual própria.</p>

      <div class="features">
        <div class="feature reveal">
          <div class="icon" aria-hidden="true">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M11 2l9 5v10l-9 5-9-5V7l9-5Z" stroke="rgba(0,0,0,.4)"/><path d="M11 7l9-5" stroke="rgba(0,0,0,.4)"/><circle cx="11" cy="12" r="3" fill="rgba(0,0,0,.5)"/></svg>
          </div>
          <h3>Organização profissional</h3>
          <p>Regulamento claro, suporte ativo e calendário estável para performance máxima.</p>
        </div>
        <div class="feature reveal">
          <div class="icon" aria-hidden="true">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="12" rx="2" stroke="rgba(0,0,0,.4)"/><path d="M7 19h10" stroke="rgba(0,0,0,.4)"/></svg>
          </div>
          <h3>Transmissão e narração</h3>
          <p>Finais ao vivo no YouTube com pacote gráfico e narração dedicados.</p>
        </div>
        <div class="feature reveal">
          <div class="icon" aria-hidden="true">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 2l3 6 6 .9-4.5 4.4 1 6.3L12 17l-5.5 2.6 1-6.3L3 8.9 9 8l3-6Z" stroke="rgba(0,0,0,.4)"/></svg>
          </div>
          <h3>Premiação em dinheiro</h3>
          <p>Valores definidos por etapa e divulgados com antecedência. Pré-temporada já confirmada.</p>
        </div>
      </div>
    </section>

    <!-- Torneios -->
    <section id="torneios">
      <h2 class="section-title">Torneios FC 26</h2>
      <p class="section-sub">Ciclo completo ao longo da temporada: formatos inspirados no futebol real, adaptados para o ritmo do Pro Clubs.</p>
      <div class="grid-4">
        <div class="card reveal">
          <h4>Pré-temporada</h4>
          <p>Arranque oficial da season. Ritmo alto, chaveamento direto e premiação confirmada.</p>
        </div>
        <div class="card reveal">
          <h4>Copa do Mundo</h4>
          <p>Seleções, fase de grupos e mata-mata. Grandeza e páginas de história para escrever.</p>
        </div>
        <div class="card reveal">
          <h4>Champions League</h4>
          <p>Clubes, noites europeias, exigência máxima. Só a elite avança.</p>
        </div>
        <div class="card reveal">
          <h4>Europa League</h4>
          <p>Tradição e rivalidade em alto nível. Espaço para surpresas e grandes campanhas.</p>
        </div>
      </div>
      <div class="callout reveal" role="note" aria-label="Aviso sobre afiliação">
        <span>Projeto independente da comunidade. Não é afiliado à EA Sports/EA FC 26.</span>
        <a class="btn btn-outline" href="#inscricao">Ver como participar</a>
      </div>
    </section>

    <!-- Premiação -->
    <section id="premiacao">
      <h2 class="section-title">Premiação</h2>
      <p class="section-sub">Transparência e seriedade. Divulgamos a premiação de cada etapa antes do início de cada torneio.</p>

      <div class="prize">
        <div class="panel reveal">
          <div class="money">Pré-temporada — R$ 250 (campeão)</div>
          <p class="note">Artilharia — R$ 50 para o goleador da competição.</p>
          <p class="note">Demais torneios contam com prêmios proporcionais à grandiosidade do formato, sempre anunciados no grupo com antecedência.</p>
        </div>
        <div class="panel reveal">
          <h4 style="margin:0 0 8px">Critérios gerais</h4>
          <ul style="margin:0; padding-left:18px; color:var(--muted); line-height:1.7">
            <li>Regras e calendário publicados antes das inscrições;</li>
            <li>Critérios de desempate claros e auditoria de resultados;</li>
            <li>Pagamentos realizados via métodos populares no Brasil.</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Como participar -->
    <section id="inscricao">
      <h2 class="section-title">Como participar</h2>
      <p class="section-sub">Processo simples para você focar no que importa: jogar bola.</p>
      <div class="steps">
        <div class="step reveal"><strong>1) Entre no grupo</strong><span>Use o botão para acessar o WhatsApp. Todas as informações oficiais saem lá.</span></div>
        <div class="step reveal"><strong>2) Monte seu elenco</strong><span>Defina capitão, tática e disponibilidade. Tenha uniformes e escudo prontos.</span></div>
        <div class="step reveal"><strong>3) Faça a inscrição</strong><span>Preencha os dados quando abrirmos as vagas. Receba o chaveamento e o calendário.</span></div>
      </div>
      <div class="cta-row" style="margin-top:22px">
        <a class="btn" href="https://chat.whatsapp.com/KS9mmpvO115EVPGs0mMg2t" target="_blank" rel="noopener">Entrar no grupo</a>
        <a class="btn btn-outline" href="#top">Voltar ao topo</a>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <div style="display:flex; align-items:center; justify-content:space-between; gap:12px; flex-wrap:wrap">
        <span>© <span id="year"></span> FC26 Pro Clubs — Todos os direitos reservados.</span>
        <span>Independente da EA Sports. Marcas citadas pertencem aos seus respectivos donos.</span>
      </div>
    </div>
  </footer>

  <script>
    // Atualiza ano no rodapé
    document.getElementById('year').textContent = new Date().getFullYear();

    // Reveal on scroll
    const io = new IntersectionObserver(entries => {
      entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('in'); });
    }, { threshold: 0.12 });
    document.querySelectorAll('.reveal').forEach(el => io.observe(el));

    // Smooth scroll para links internos
    document.querySelectorAll('a[href^="#"]').forEach(a => {
      a.addEventListener('click', e => {
        const id = a.getAttribute('href').slice(1);
        const el = document.getElementById(id);
        if (el) {
          e.preventDefault();
          window.scrollTo({ top: el.getBoundingClientRect().top + window.scrollY - 70, behavior: 'smooth' });
        }
      });
    });
  </script>
</body>
</html>
