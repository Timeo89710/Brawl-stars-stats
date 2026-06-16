<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Brawl Stars — Le jeu de combat ultime</title>
  <link href="https://fonts.googleapis.com/css2?family=Bangers&family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --gold: #FFD700;
      --red: #FF4757;
      --cyan: #00D2FF;
      --dark: #0F0F1E;
      --card: #1E1E35;
      --card2: #252540;
      --purple: #7C4DFF;
      --green: #00E676;
      --text: #E8E8FF;
      --muted: #8888AA;
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'Inter', sans-serif;
      background: var(--dark);
      color: var(--text);
      overflow-x: hidden;
    }

    /* ── NAV ── */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 1rem 2rem;
      background: rgba(15,15,30,0.85);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(255,215,0,0.15);
    }
    .nav-logo {
      font-family: 'Bangers', cursive;
      font-size: 1.8rem;
      letter-spacing: 2px;
      color: var(--gold);
      text-shadow: 0 0 20px rgba(255,215,0,0.5);
    }
    .nav-links { display: flex; gap: 2rem; list-style: none; }
    .nav-links a {
      color: var(--muted);
      text-decoration: none;
      font-size: 0.9rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 1px;
      transition: color 0.2s;
    }
    .nav-links a:hover { color: var(--gold); }
    .nav-cta {
      background: var(--gold);
      color: #000;
      border: none;
      padding: 0.55rem 1.4rem;
      border-radius: 50px;
      font-weight: 700;
      font-size: 0.85rem;
      cursor: pointer;
      text-transform: uppercase;
      letter-spacing: 1px;
      transition: transform 0.15s, box-shadow 0.15s;
    }
    .nav-cta:hover {
      transform: scale(1.05);
      box-shadow: 0 0 20px rgba(255,215,0,0.5);
    }

    /* ── HERO ── */
    #hero {
      min-height: 100vh;
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      text-align: center;
      padding: 6rem 2rem 4rem;
      position: relative;
      overflow: hidden;
    }

    .hero-bg {
      position: absolute; inset: 0;
      background:
        radial-gradient(ellipse 80% 60% at 50% 40%, rgba(124,77,255,0.18) 0%, transparent 70%),
        radial-gradient(ellipse 50% 40% at 80% 70%, rgba(255,71,87,0.12) 0%, transparent 60%),
        radial-gradient(ellipse 40% 30% at 20% 30%, rgba(0,210,255,0.1) 0%, transparent 60%);
    }

    .stars-canvas {
      position: absolute; inset: 0; pointer-events: none;
    }

    .hero-eyebrow {
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 4px;
      text-transform: uppercase;
      color: var(--cyan);
      margin-bottom: 1.2rem;
      opacity: 0;
      animation: fadeUp 0.6s 0.2s forwards;
    }

    h1 {
      font-family: 'Bangers', cursive;
      font-size: clamp(4rem, 12vw, 9rem);
      line-height: 0.9;
      letter-spacing: 4px;
      text-transform: uppercase;
      color: #fff;
      text-shadow: 4px 4px 0 var(--red), 8px 8px 0 rgba(255,71,87,0.3);
      opacity: 0;
      animation: fadeUp 0.7s 0.4s forwards;
      position: relative;
      z-index: 1;
    }

    h1 span { color: var(--gold); text-shadow: 4px 4px 0 #B8860B, 0 0 40px rgba(255,215,0,0.4); }

    .hero-sub {
      max-width: 520px;
      margin: 1.5rem auto 0;
      font-size: 1.1rem;
      color: var(--muted);
      line-height: 1.6;
      opacity: 0;
      animation: fadeUp 0.7s 0.6s forwards;
    }

    .hero-actions {
      display: flex; gap: 1rem; flex-wrap: wrap; justify-content: center;
      margin-top: 2.5rem;
      opacity: 0;
      animation: fadeUp 0.7s 0.8s forwards;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--gold), #FFA000);
      color: #000;
      border: none;
      padding: 1rem 2.5rem;
      border-radius: 50px;
      font-weight: 800;
      font-size: 1rem;
      cursor: pointer;
      text-transform: uppercase;
      letter-spacing: 1.5px;
      transition: transform 0.15s, box-shadow 0.15s;
      box-shadow: 0 4px 20px rgba(255,215,0,0.3);
    }
    .btn-primary:hover { transform: translateY(-3px) scale(1.03); box-shadow: 0 8px 30px rgba(255,215,0,0.5); }

    .btn-secondary {
      background: transparent;
      color: var(--text);
      border: 2px solid rgba(255,255,255,0.2);
      padding: 1rem 2.5rem;
      border-radius: 50px;
      font-weight: 700;
      font-size: 1rem;
      cursor: pointer;
      text-transform: uppercase;
      letter-spacing: 1.5px;
      transition: border-color 0.2s, color 0.2s;
    }
    .btn-secondary:hover { border-color: var(--cyan); color: var(--cyan); }

    .hero-stats {
      display: flex; gap: 3rem; flex-wrap: wrap; justify-content: center;
      margin-top: 4rem;
      opacity: 0;
      animation: fadeUp 0.7s 1s forwards;
    }
    .stat { text-align: center; }
    .stat-num {
      font-family: 'Bangers', cursive;
      font-size: 2.8rem;
      color: var(--gold);
      letter-spacing: 2px;
    }
    .stat-label { font-size: 0.75rem; color: var(--muted); text-transform: uppercase; letter-spacing: 2px; margin-top: 0.2rem; }

    /* ── SECTION GÉNÉRALE ── */
    section { padding: 5rem 2rem; max-width: 1200px; margin: 0 auto; }

    .section-tag {
      display: inline-block;
      font-size: 0.7rem;
      font-weight: 700;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--cyan);
      background: rgba(0,210,255,0.1);
      border: 1px solid rgba(0,210,255,0.3);
      padding: 0.3rem 0.8rem;
      border-radius: 50px;
      margin-bottom: 1rem;
    }

    h2 {
      font-family: 'Bangers', cursive;
      font-size: clamp(2.5rem, 6vw, 4.5rem);
      letter-spacing: 3px;
      text-transform: uppercase;
      line-height: 1;
      margin-bottom: 1rem;
    }

    /* ── MODES DE JEU ── */
    #modes { max-width: 1200px; }

    .modes-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.2rem;
      margin-top: 2.5rem;
    }

    .mode-card {
      background: var(--card);
      border: 1px solid rgba(255,255,255,0.07);
      border-radius: 16px;
      padding: 1.8rem;
      transition: transform 0.2s, border-color 0.2s, box-shadow 0.2s;
      cursor: pointer;
    }
    .mode-card:hover {
      transform: translateY(-4px);
      border-color: var(--color);
      box-shadow: 0 8px 30px rgba(0,0,0,0.3), 0 0 0 1px var(--color);
    }

    .mode-icon {
      width: 56px; height: 56px;
      border-radius: 14px;
      background: rgba(255,255,255,0.06);
      display: flex; align-items: center; justify-content: center;
      font-size: 1.8rem;
      margin-bottom: 1.2rem;
    }

    .mode-card h3 {
      font-family: 'Bangers', cursive;
      font-size: 1.5rem;
      letter-spacing: 2px;
      color: var(--color, var(--gold));
      margin-bottom: 0.5rem;
    }
    .mode-card p { font-size: 0.9rem; color: var(--muted); line-height: 1.6; }
    .mode-players {
      margin-top: 1rem;
      font-size: 0.75rem;
      font-weight: 700;
      color: var(--color, var(--gold));
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    /* ── BRAWLERS ── */
    #brawlers { max-width: 1200px; }

    .brawlers-intro { max-width: 540px; }
    .brawlers-intro p { color: var(--muted); line-height: 1.7; margin-top: 0.8rem; }

    .rarity-filters {
      display: flex; gap: 0.6rem; flex-wrap: wrap;
      margin: 2rem 0 1.5rem;
    }
    .filter-btn {
      background: transparent;
      border: 1px solid rgba(255,255,255,0.15);
      color: var(--muted);
      padding: 0.4rem 1rem;
      border-radius: 50px;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s;
      text-transform: uppercase;
      letter-spacing: 1px;
    }
    .filter-btn.active, .filter-btn:hover {
      border-color: var(--gold);
      color: var(--gold);
      background: rgba(255,215,0,0.08);
    }

    .brawlers-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
      gap: 1rem;
    }

    .brawler-card {
      background: var(--card);
      border: 1px solid rgba(255,255,255,0.07);
      border-radius: 14px;
      padding: 1.2rem 1rem;
      text-align: center;
      transition: transform 0.2s, border-color 0.2s;
      cursor: pointer;
      position: relative;
      overflow: hidden;
    }
    .brawler-card::before {
      content: '';
      position: absolute; top: 0; left: 0; right: 0; height: 3px;
      background: var(--rarity-color);
    }
    .brawler-card:hover { transform: translateY(-4px); border-color: var(--rarity-color); }

    .brawler-avatar {
      width: 70px; height: 70px;
      border-radius: 50%;
      background: var(--card2);
      margin: 0 auto 0.8rem;
      display: flex; align-items: center; justify-content: center;
      font-size: 2.2rem;
      border: 2px solid var(--rarity-color);
    }
    .brawler-name {
      font-family: 'Bangers', cursive;
      font-size: 1.05rem;
      letter-spacing: 1.5px;
      color: #fff;
      margin-bottom: 0.3rem;
    }
    .brawler-type {
      font-size: 0.7rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--rarity-color);
    }
    .brawler-hp {
      display: flex; align-items: center; justify-content: center; gap: 0.3rem;
      margin-top: 0.6rem;
      font-size: 0.75rem;
      color: var(--muted);
    }

    /* ── FEATURES ── */
    #features { max-width: 1200px; }

    .features-layout {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 3rem;
      align-items: center;
      margin-top: 3rem;
    }

    .feature-list { display: flex; flex-direction: column; gap: 1.5rem; }
    .feature-item {
      display: flex; gap: 1rem; align-items: flex-start;
      background: var(--card);
      border: 1px solid rgba(255,255,255,0.06);
      border-radius: 14px;
      padding: 1.2rem;
      transition: border-color 0.2s;
    }
    .feature-item:hover { border-color: rgba(255,215,0,0.3); }
    .feature-icon {
      font-size: 1.6rem;
      width: 48px; height: 48px;
      background: rgba(255,215,0,0.08);
      border-radius: 12px;
      display: flex; align-items: center; justify-content: center;
      flex-shrink: 0;
    }
    .feature-text h4 {
      font-family: 'Bangers', cursive;
      font-size: 1.15rem;
      letter-spacing: 1.5px;
      color: var(--gold);
      margin-bottom: 0.3rem;
    }
    .feature-text p { font-size: 0.85rem; color: var(--muted); line-height: 1.6; }

    .phone-mockup {
      background: var(--card2);
      border-radius: 28px;
      border: 2px solid rgba(255,255,255,0.1);
      padding: 2rem;
      display: flex; align-items: center; justify-content: center;
      min-height: 400px;
      position: relative;
      overflow: hidden;
    }
    .phone-mockup::before {
      content: '';
      position: absolute; inset: 0;
      background: radial-gradient(ellipse at 50% 0%, rgba(124,77,255,0.3) 0%, transparent 60%);
    }
    .phone-content {
      text-align: center; position: relative; z-index: 1;
    }
    .phone-emoji { font-size: 5rem; line-height: 1; }
    .phone-text {
      font-family: 'Bangers', cursive;
      font-size: 1.8rem;
      letter-spacing: 3px;
      color: var(--gold);
      margin-top: 1rem;
    }
    .phone-sub { font-size: 0.8rem; color: var(--muted); margin-top: 0.5rem; }

    /* ── SAISON ── */
    #saison {
      max-width: 100%;
      padding: 5rem 2rem;
      background: linear-gradient(135deg, rgba(124,77,255,0.1) 0%, rgba(255,71,87,0.05) 100%);
      border-top: 1px solid rgba(255,255,255,0.06);
      border-bottom: 1px solid rgba(255,255,255,0.06);
    }
    .saison-inner { max-width: 1200px; margin: 0 auto; }
    .saison-layout {
      display: grid; grid-template-columns: 1fr 1fr; gap: 3rem; align-items: center;
      margin-top: 2.5rem;
    }
    .pass-card {
      background: var(--card);
      border-radius: 20px;
      padding: 2rem;
      border: 1px solid rgba(124,77,255,0.3);
      box-shadow: 0 0 40px rgba(124,77,255,0.1);
    }
    .pass-header { display: flex; align-items: center; gap: 1rem; margin-bottom: 1.5rem; }
    .pass-badge {
      background: linear-gradient(135deg, var(--purple), #E040FB);
      padding: 0.4rem 1rem;
      border-radius: 50px;
      font-size: 0.75rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 1.5px;
      color: #fff;
    }
    .pass-tiers { display: flex; flex-direction: column; gap: 0.6rem; }
    .tier {
      display: flex; align-items: center; gap: 0.8rem;
      background: rgba(255,255,255,0.04);
      border-radius: 10px;
      padding: 0.7rem 1rem;
    }
    .tier-num {
      font-family: 'Bangers', cursive;
      font-size: 1.1rem;
      color: var(--gold);
      width: 24px;
      letter-spacing: 1px;
    }
    .tier-bar {
      flex: 1;
      height: 6px;
      background: rgba(255,255,255,0.08);
      border-radius: 3px;
      overflow: hidden;
    }
    .tier-fill { height: 100%; border-radius: 3px; transition: width 1s ease; }
    .tier-reward { font-size: 1rem; }

    .saison-info h3 {
      font-family: 'Bangers', cursive;
      font-size: 2rem;
      letter-spacing: 2px;
      color: var(--purple);
      margin-bottom: 1rem;
    }
    .saison-info p { color: var(--muted); line-height: 1.7; margin-bottom: 1.5rem; }
    .saison-rewards { display: flex; flex-wrap: wrap; gap: 0.8rem; }
    .reward-chip {
      background: rgba(255,255,255,0.06);
      border: 1px solid rgba(255,255,255,0.1);
      border-radius: 8px;
      padding: 0.5rem 0.9rem;
      font-size: 0.8rem;
      font-weight: 600;
      color: var(--text);
      display: flex; align-items: center; gap: 0.4rem;
    }

    /* ── CTA FINALE ── */
    #download {
      max-width: 100%;
      padding: 6rem 2rem;
      text-align: center;
      position: relative;
      overflow: hidden;
    }
    #download::before {
      content: '';
      position: absolute; inset: 0;
      background: radial-gradient(ellipse 70% 80% at 50% 50%, rgba(255,215,0,0.07) 0%, transparent 70%);
    }
    .download-inner { position: relative; z-index: 1; max-width: 600px; margin: 0 auto; }
    #download h2 { font-size: clamp(3rem, 8vw, 6rem); }
    #download p { color: var(--muted); margin: 1rem 0 2.5rem; font-size: 1.1rem; line-height: 1.7; }
    .store-buttons { display: flex; justify-content: center; gap: 1rem; flex-wrap: wrap; }
    .store-btn {
      display: flex; align-items: center; gap: 0.8rem;
      background: var(--card);
      border: 1px solid rgba(255,255,255,0.15);
      border-radius: 14px;
      padding: 0.9rem 1.8rem;
      cursor: pointer;
      transition: border-color 0.2s, transform 0.15s;
      text-decoration: none; color: var(--text);
    }
    .store-btn:hover { border-color: var(--gold); transform: translateY(-2px); }
    .store-btn-icon { font-size: 1.8rem; }
    .store-btn-text { text-align: left; }
    .store-btn-small { font-size: 0.65rem; color: var(--muted); text-transform: uppercase; letter-spacing: 1px; }
    .store-btn-big { font-size: 1rem; font-weight: 700; }

    /* ── FOOTER ── */
    footer {
      border-top: 1px solid rgba(255,255,255,0.06);
      padding: 2rem;
      text-align: center;
      font-size: 0.8rem;
      color: var(--muted);
    }
    footer span { color: var(--gold); }

    /* ── ANIMATIONS ── */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .reveal {
      opacity: 0;
      transform: translateY(30px);
      transition: opacity 0.6s, transform 0.6s;
    }
    .reveal.visible { opacity: 1; transform: none; }

    @media (max-width: 768px) {
      .nav-links { display: none; }
      .features-layout, .saison-layout { grid-template-columns: 1fr; }
      .hero-stats { gap: 2rem; }
    }
  </style>
</head>
<body>

  <!-- NAV -->
  <nav>
    <div class="nav-logo">⚡ Brawl Stars</div>
    <ul class="nav-links">
      <li><a href="#modes">Modes</a></li>
      <li><a href="#brawlers">Brawlers</a></li>
      <li><a href="#features">Fonctionnalités</a></li>
      <li><a href="#saison">Saison</a></li>
    </ul>
    <button class="nav-cta" onclick="document.getElementById('download').scrollIntoView({behavior:'smooth'})">Jouer Gratuit</button>
  </nav>

  <!-- HERO -->
  <div id="hero">
    <div class="hero-bg"></div>
    <canvas class="stars-canvas" id="starsCanvas"></canvas>
    <p class="hero-eyebrow">🏆 Saison 31 — En cours maintenant</p>
    <h1>BRAWL<br><span>STARS</span></h1>
    <p class="hero-sub">Des batailles explosives en 3v3, des boss fights épiques et des arènes qui changent tout. Choisis ton brawler. Écrase la concurrence.</p>
    <div class="hero-actions">
      <button class="btn-primary" onclick="document.getElementById('download').scrollIntoView({behavior:'smooth'})">⚡ Jouer maintenant</button>
      <button class="btn-secondary" onclick="document.getElementById('brawlers').scrollIntoView({behavior:'smooth'})">Découvrir les Brawlers</button>
    </div>
    <div class="hero-stats">
      <div class="stat"><div class="stat-num">80+</div><div class="stat-label">Brawlers</div></div>
      <div class="stat"><div class="stat-num">15</div><div class="stat-label">Modes de jeu</div></div>
      <div class="stat"><div class="stat-num">500M+</div><div class="stat-label">Joueurs</div></div>
      <div class="stat"><div class="stat-num">F2P</div><div class="stat-label">Gratuit</div></div>
    </div>
  </div>

  <!-- MODES DE JEU -->
  <section id="modes">
    <div class="reveal">
      <div class="section-tag">⚔️ Modes de jeu</div>
      <h2>Chaque match, <span style="color:var(--red)">une nouvelle</span> arène</h2>
    </div>
    <div class="modes-grid reveal">
      <div class="mode-card" style="--color: #FF4757">
        <div class="mode-icon">💎</div>
        <h3>Gem Grab</h3>
        <p>Collectez 10 gemmes et tenez-les pendant 15 secondes. Un seul mort peut tout changer en une seconde.</p>
        <div class="mode-players">👥 3 contre 3</div>
      </div>
      <div class="mode-card" style="--color: #FFD700">
        <div class="mode-icon">⭐</div>
        <h3>Showdown</h3>
        <p>Battle royale solo ou duo. 10 joueurs, 1 survivant. Ramassez des power cubes et éliminez tous vos adversaires.</p>
        <div class="mode-players">👤 10 joueurs — Solo / Duo</div>
      </div>
      <div class="mode-card" style="--color: #00E676">
        <div class="mode-icon">⚽</div>
        <h3>Brawl Ball</h3>
        <p>Le foot version Brawl Stars. Marquez 2 buts avant l'adversaire. Tirs, blocages et chaos total.</p>
        <div class="mode-players">👥 3 contre 3</div>
      </div>
      <div class="mode-card" style="--color: #00D2FF">
        <div class="mode-icon">🏰</div>
        <h3>Siege</h3>
        <p>Collectez des boulons pour construire votre robot d'assaut et attaquez le coffre-fort ennemi avant la fin du temps.</p>
        <div class="mode-players">👥 3 contre 3</div>
      </div>
      <div class="mode-card" style="--color: #E040FB">
        <div class="mode-icon">🧟</div>
        <h3>Boss Fight</h3>
        <p>3 brawlers contre un Boss surpuissant contrôlé par le jeu. Travaillez en équipe ou perdez ensemble.</p>
        <div class="mode-players">👥 3 joueurs coop</div>
      </div>
      <div class="mode-card" style="--color: #FF9800">
        <div class="mode-icon">🏆</div>
        <h3>Club League</h3>
        <p>Affrontez d'autres clubs dans une ligue hebdomadaire. Grimpez les échelons et gagnez des récompenses exclusives.</p>
        <div class="mode-players">🏅 Compétitif — Club 30v30</div>
      </div>
    </div>
  </section>

  <!-- BRAWLERS -->
  <section id="brawlers">
    <div class="brawlers-intro reveal">
      <div class="section-tag">🦸 Roster</div>
      <h2>Tes <span style="color:var(--cyan)">champions</span> t'attendent</h2>
      <p>80+ brawlers uniques, chacun avec une Super, une attaque de base et deux gadgets. Débloquez-les tous.</p>
    </div>
    <div class="rarity-filters reveal">
      <button class="filter-btn active">Tous</button>
      <button class="filter-btn" style="--c:#64B5F6">Commun</button>
      <button class="filter-btn" style="--c:#81C784">Rare</button>
      <button class="filter-btn" style="--c:#FFB74D">Super Rare</button>
      <button class="filter-btn" style="--c:#CE93D8">Épique</button>
      <button class="filter-btn" style="--c:#FF7043">Mythique</button>
      <button class="filter-btn" style="--c:#FFD700">Légendaire</button>
    </div>
    <div class="brawlers-grid reveal" id="brawlersGrid"></div>
  </section>

  <!-- FEATURES -->
  <section id="features">
    <div class="reveal">
      <div class="section-tag">🎮 Gameplay</div>
      <h2>Pensé pour <span style="color:var(--gold)">l'action</span> pure</h2>
    </div>
    <div class="features-layout">
      <div class="feature-list reveal">
        <div class="feature-item">
          <div class="feature-icon">⚡</div>
          <div class="feature-text">
            <h4>Matchs de 2-3 minutes</h4>
            <p>Des parties rapides et intenses conçues pour mobile. Une session de bus ou une longue série — vous choisissez.</p>
          </div>
        </div>
        <div class="feature-item">
          <div class="feature-icon">🎨</div>
          <div class="feature-text">
            <h4>Skins & Personnalisation</h4>
            <p>Des centaines de skins, pins, effets de victoire et animations de spawn. Exprimez votre style.</p>
          </div>
        </div>
        <div class="feature-item">
          <div class="feature-icon">🌍</div>
          <div class="feature-text">
            <h4>Classement mondial</h4>
            <p>Grimpez jusqu'au rang Maître, dépassez 50 000 trophées et affrontez les meilleurs joueurs de la planète.</p>
          </div>
        </div>
        <div class="feature-item">
          <div class="feature-icon">🤝</div>
          <div class="feature-text">
            <h4>Clubs & Amis</h4>
            <p>Rejoignez un club de 30 membres, participez aux guerres et montez en ligue ensemble chaque semaine.</p>
          </div>
        </div>
      </div>
      <div class="phone-mockup reveal">
        <div class="phone-content">
          <div class="phone-emoji">🏆</div>
          <div class="phone-text">BRAWL ON</div>
          <div class="phone-sub">Disponible sur iOS & Android</div>
          <div style="margin-top:2rem; display:flex; flex-direction:column; gap:0.8rem;">
            <div style="background:rgba(255,215,0,0.08); border:1px solid rgba(255,215,0,0.2); border-radius:12px; padding:0.8rem 1.2rem; font-size:0.8rem; color:var(--muted);">
              🏅 <strong style="color:#fff">Vous avez atteint le top 1000 mondial !</strong>
            </div>
            <div style="background:rgba(0,230,118,0.06); border:1px solid rgba(0,230,118,0.2); border-radius:12px; padding:0.8rem 1.2rem; font-size:0.8rem; color:var(--muted);">
              ⭐ <strong style="color:#fff">Nouveau brawler débloqué — Leon !</strong>
            </div>
            <div style="background:rgba(0,210,255,0.06); border:1px solid rgba(0,210,255,0.2); border-radius:12px; padding:0.8rem 1.2rem; font-size:0.8rem; color:var(--muted);">
              🎁 <strong style="color:#fff">Récompense journalière disponible</strong>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- SAISON -->
  <section id="saison" style="padding:5rem 2rem; max-width:100%;">
    <div class="saison-inner">
      <div class="reveal">
        <div class="section-tag">🌟 Saison actuelle</div>
        <h2>Saison 31 — <span style="color:var(--purple)">L'Ère des Titans</span></h2>
      </div>
      <div class="saison-layout">
        <div class="pass-card reveal">
          <div class="pass-header">
            <span style="font-family:'Bangers',cursive; font-size:1.3rem; letter-spacing:2px;">Brawl Pass+</span>
            <span class="pass-badge">Premium</span>
          </div>
          <div class="pass-tiers">
            <div class="tier">
              <div class="tier-num">1</div>
              <div class="tier-bar"><div class="tier-fill" style="width:100%; background:linear-gradient(90deg,var(--gold),#FFA000);"></div></div>
              <div class="tier-reward">💎</div>
            </div>
            <div class="tier">
              <div class="tier-num">10</div>
              <div class="tier-bar"><div class="tier-fill" style="width:85%; background:linear-gradient(90deg,var(--purple),#E040FB);"></div></div>
              <div class="tier-reward">🦸</div>
            </div>
            <div class="tier">
              <div class="tier-num">30</div>
              <div class="tier-bar"><div class="tier-fill" style="width:60%; background:linear-gradient(90deg,var(--red),#FF6B35);"></div></div>
              <div class="tier-reward">⚡</div>
            </div>
            <div class="tier">
              <div class="tier-num">70</div>
              <div class="tier-bar"><div class="tier-fill" style="width:35%; background:linear-gradient(90deg,var(--cyan),#00E5FF);"></div></div>
              <div class="tier-reward">🏆</div>
            </div>
          </div>
          <div style="margin-top:1.2rem; font-size:0.8rem; color:var(--muted);">
            Progression jusqu'au tier 70 — 1 750+ récompenses
          </div>
        </div>
        <div class="saison-info reveal">
          <h3>Une nouvelle épopée vous attend</h3>
          <p>L'Ère des Titans arrive avec 3 nouveaux brawlers, une carte exclusive et un méta entièrement repensé. Plus de 1 750 récompenses à débloquer en jouant — gratuitement ou avec le Pass.</p>
          <div class="saison-rewards">
            <div class="reward-chip">🦸 3 Nouveaux Brawlers</div>
            <div class="reward-chip">🎨 12 Skins Exclusifs</div>
            <div class="reward-chip">💎 Gemmes & Crédits</div>
            <div class="reward-chip">🗺️ 8 Nouvelles Cartes</div>
            <div class="reward-chip">⚡ Modificateurs de saison</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- CTA DOWNLOAD -->
  <section id="download">
    <div class="download-inner reveal">
      <div class="section-tag">📲 Téléchargement</div>
      <h2>Prêt à <span style="color:var(--gold)">BRAWL</span> ?</h2>
      <p>Gratuit à télécharger, fun immédiatement. Rejoignez 500 millions de joueurs sur iOS et Android.</p>
      <div class="store-buttons">
        <a href="#" class="store-btn">
          <div class="store-btn-icon">🍎</div>
          <div class="store-btn-text">
            <div class="store-btn-small">Télécharger sur</div>
            <div class="store-btn-big">App Store</div>
          </div>
        </a>
        <a href="#" class="store-btn">
          <div class="store-btn-icon">🤖</div>
          <div class="store-btn-text">
            <div class="store-btn-small">Disponible sur</div>
            <div class="store-btn-big">Google Play</div>
          </div>
        </a>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <p>© 2024 <span>Brawl Stars Fan Site</span> — Non affilié à Supercell · Fait avec ⚡ et beaucoup de trophées</p>
  </footer>

  <script>
    /* ── ÉTOILES ANIMÉES ── */
    const canvas = document.getElementById('starsCanvas');
    const ctx = canvas.getContext('2d');
    let stars = [];

    function resizeCanvas() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }

    function createStar() {
      return {
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        r: Math.random() * 1.5 + 0.3,
        alpha: Math.random(),
        speed: Math.random() * 0.4 + 0.1,
        dir: Math.random() * Math.PI * 2,
        pulse: Math.random() * Math.PI * 2,
      };
    }

    function initStars() {
      stars = Array.from({length: 120}, createStar);
    }

    function drawStars(t) {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      stars.forEach(s => {
        s.pulse += 0.02;
        const a = Math.abs(Math.sin(s.pulse)) * 0.7 + 0.1;
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(255,215,0,${a})`;
        ctx.fill();
        s.x += Math.cos(s.dir) * s.speed * 0.3;
        s.y += Math.sin(s.dir) * s.speed * 0.3;
        if (s.x < 0 || s.x > canvas.width || s.y < 0 || s.y > canvas.height) {
          Object.assign(s, createStar());
        }
      });
      requestAnimationFrame(drawStars);
    }

    resizeCanvas();
    initStars();
    requestAnimationFrame(drawStars);
    window.addEventListener('resize', () => { resizeCanvas(); initStars(); });

    /* ── BRAWLERS DATA ── */
    const brawlers = [
      { name: 'Shelly', emoji: '🤠', type: 'Tank', rarity: 'Commun', color: '#64B5F6', hp: '❤️ 2800' },
      { name: 'Colt', emoji: '🔫', type: 'Tireur', rarity: 'Commun', color: '#64B5F6', hp: '❤️ 2400' },
      { name: 'Bull', emoji: '🐂', type: 'Tank', rarity: 'Commun', color: '#64B5F6', hp: '❤️ 4200' },
      { name: 'Brock', emoji: '🚀', type: 'Tireur', rarity: 'Rare', color: '#81C784', hp: '❤️ 2800' },
      { name: 'El Primo', emoji: '🥊', type: 'Tank', rarity: 'Rare', color: '#81C784', hp: '❤️ 5600' },
      { name: 'Barley', emoji: '🍺', type: 'Lanceur', rarity: 'Rare', color: '#81C784', hp: '❤️ 2800' },
      { name: 'Poco', emoji: '🎸', type: 'Support', rarity: 'Rare', color: '#81C784', hp: '❤️ 3400' },
      { name: 'Rosa', emoji: '🌿', type: 'Tank', rarity: 'Rare', color: '#81C784', hp: '❤️ 5000' },
      { name: 'Jessie', emoji: '⚙️', type: 'Contrôle', rarity: 'Super Rare', color: '#FFB74D', hp: '❤️ 2800' },
      { name: 'Penny', emoji: '🏴‍☠️', type: 'Tireur', rarity: 'Super Rare', color: '#FFB74D', hp: '❤️ 2800' },
      { name: 'Piper', emoji: '☂️', type: 'Sniper', rarity: 'Épique', color: '#CE93D8', hp: '❤️ 2400' },
      { name: 'Pam', emoji: '🔧', type: 'Support', rarity: 'Épique', color: '#CE93D8', hp: '❤️ 4800' },
      { name: 'Spike', emoji: '🌵', type: 'Contrôle', rarity: 'Légendaire', color: '#FFD700', hp: '❤️ 2800' },
      { name: 'Crow', emoji: '🐦', type: 'Assassin', rarity: 'Légendaire', color: '#FFD700', hp: '❤️ 2400' },
      { name: 'Leon', emoji: '🦁', type: 'Assassin', rarity: 'Légendaire', color: '#FFD700', hp: '❤️ 2800' },
      { name: 'Sandy', emoji: '😴', type: 'Contrôle', rarity: 'Légendaire', color: '#FFD700', hp: '❤️ 3200' },
    ];

    const grid = document.getElementById('brawlersGrid');
    brawlers.forEach(b => {
      const el = document.createElement('div');
      el.className = 'brawler-card';
      el.style.setProperty('--rarity-color', b.color);
      el.innerHTML = `
        <div class="brawler-avatar">${b.emoji}</div>
        <div class="brawler-name">${b.name}</div>
        <div class="brawler-type">${b.rarity}</div>
        <div class="brawler-hp">${b.hp}</div>
      `;
      grid.appendChild(el);
    });

    /* ── FILTRES ── */
    document.querySelectorAll('.filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        const rarity = btn.textContent.trim();
        document.querySelectorAll('.brawler-card').forEach((card, i) => {
          const b = brawlers[i];
          const show = rarity === 'Tous' || b.rarity === rarity;
          card.style.display = show ? '' : 'none';
        });
      });
    });

    /* ── REVEAL ON SCROLL ── */
    const observer = new IntersectionObserver(entries => {
      entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
    }, { threshold: 0.1 });

    document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
  </script>
</body>
</html>
