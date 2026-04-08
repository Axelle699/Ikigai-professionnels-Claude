# Ikigai-professionnels-Claude
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Formation Ikigai pour les professionnels de l'accompagnement – 2 jours pour clarifier votre positionnement et intégrer la méthode dans votre pratique." />
  <title>Ikigai pour les professionnels de l'accompagnement</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet" />

  <style>
    :root {
      --c-gouts:       #d7f466;
      --c-talents:     #ce25a2;
      --c-competences: #a374fe;
      --c-besoins:     #45b3d9;
      --c-white:       #fefefe;
      --c-grey:        #777;
      --c-dark:        #1a1a2e;
      --c-text:        #2d2d2d;
      --c-light:       #f5f5fb;
      --c-mid:         #eeeef8;
      --font-display: 'Playfair Display', Georgia, serif;
      --font-body:    'DM Sans', system-ui, sans-serif;
      --radius: 14px;
      --shadow: 0 4px 28px rgba(100,80,180,0.09);
      --shadow-lg: 0 8px 48px rgba(100,80,180,0.13);
    }

    *, *::before, *::after { box-sizing:border-box; margin:0; padding:0; }
    html { scroll-behavior:smooth; }
    body { font-family:var(--font-body); color:var(--c-text); background:var(--c-white); line-height:1.75; font-size:1rem; }
    img  { max-width:100%; display:block; }
    a    { color:inherit; }
    h1,h2,h3 { font-family:var(--font-display); line-height:1.2; }

    .skip-link { position:absolute; left:-9999px; top:0; background:var(--c-talents); color:#fff; padding:.5rem 1rem; z-index:9999; border-radius:0 0 var(--radius) 0; }
    .skip-link:focus { left:0; }

    /* HEADER */
    header { background:var(--c-white); position:relative; overflow:hidden; border-bottom:1px solid var(--c-mid); }
    header::before { content:''; position:absolute; width:560px; height:560px; border-radius:50%; background:radial-gradient(circle,rgba(215,244,102,.35) 0%,transparent 65%); top:-200px; right:-150px; pointer-events:none; }
    header::after  { content:''; position:absolute; width:400px; height:400px; border-radius:50%; background:radial-gradient(circle,rgba(69,179,217,.2) 0%,transparent 65%); bottom:-120px; left:-80px; pointer-events:none; }

    .header-inner { max-width:1100px; margin:0 auto; padding:3rem 1.5rem 3.5rem; display:grid; grid-template-columns:auto 1fr; gap:2.5rem; align-items:center; position:relative; z-index:1; }

    .logo-placeholder { width:110px; height:110px; border-radius:50%; background:linear-gradient(135deg,var(--c-gouts),var(--c-besoins)); display:flex; align-items:center; justify-content:center; font-family:var(--font-display); font-size:1.4rem; color:var(--c-dark); font-weight:700; flex-shrink:0; box-shadow:0 4px 20px rgba(215,244,102,.4); }

    .badge { display:inline-block; background:var(--c-dark); color:var(--c-gouts); font-size:.73rem; font-weight:700; letter-spacing:.13em; text-transform:uppercase; padding:.3rem .9rem; border-radius:99px; margin-bottom:1rem; }

    header h1 { font-size:clamp(1.8rem,4vw,3rem); font-weight:900; color:var(--c-dark); margin-bottom:.75rem; }
    header h1 em { font-style:italic; color:var(--c-talents); }
    .accroche { font-size:1.05rem; color:var(--c-grey); max-width:560px; margin-bottom:1.5rem; }
    .header-meta { display:flex; flex-wrap:wrap; gap:.75rem; }
    .meta-chip { display:flex; align-items:center; gap:.45rem; background:var(--c-light); border:1px solid var(--c-mid); padding:.4rem 1rem; border-radius:99px; font-size:.87rem; color:var(--c-text); font-weight:500; }

    /* NAV */
    nav.sticky-nav { position:sticky; top:0; background:var(--c-white); border-bottom:2px solid var(--c-mid); z-index:100; box-shadow:0 2px 12px rgba(163,116,254,.08); }
    .nav-inner { max-width:1100px; margin:0 auto; padding:0 1.5rem; display:flex; overflow-x:auto; scrollbar-width:none; }
    .nav-inner::-webkit-scrollbar { display:none; }
    nav a { text-decoration:none; font-size:.87rem; font-weight:500; padding:.9rem 1.1rem; color:var(--c-grey); border-bottom:3px solid transparent; transition:color .2s,border-color .2s; white-space:nowrap; }
    nav a:hover,nav a:focus { color:var(--c-talents); border-bottom-color:var(--c-talents); }

    /* LAYOUT */
    .section { padding:4.5rem 1.5rem; }
    .section-inner { max-width:1100px; margin:0 auto; }
    .section-alt { background:var(--c-light); }
    .section-label { font-size:.73rem; font-weight:700; letter-spacing:.15em; text-transform:uppercase; color:var(--c-talents); margin-bottom:.4rem; }
    .section-title { font-size:clamp(1.5rem,3vw,2.2rem); color:var(--c-dark); margin-bottom:.5rem; }
    .section-intro { color:var(--c-grey); max-width:640px; margin-bottom:2.5rem; font-size:1.02rem; }

    /* SPHÈRES */
    .spheres-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(230px,1fr)); gap:1.25rem; }
    .sphere-card { border-radius:var(--radius); padding:1.75rem 1.5rem; background:var(--c-white); box-shadow:var(--shadow); transition:transform .2s,box-shadow .2s; }
    .sphere-card:hover { transform:translateY(-3px); box-shadow:var(--shadow-lg); }
    .sphere-card--gouts   { border-top:4px solid var(--c-gouts); }
    .sphere-card--talents { border-top:4px solid var(--c-talents); }
    .sphere-card--comp    { border-top:4px solid var(--c-competences); }
    .sphere-card--besoins { border-top:4px solid var(--c-besoins); }
    .sphere-icon { font-size:2rem; margin-bottom:.75rem; }
    .sphere-card h3 { font-family:var(--font-display); font-size:1.1rem; margin-bottom:.4rem; }
    .sphere-card--gouts   h3 { color:#7a9600; }
    .sphere-card--talents h3 { color:var(--c-talents); }
    .sphere-card--comp    h3 { color:#6b42d6; }
    .sphere-card--besoins h3 { color:#1e87b0; }
    .sphere-card p { font-size:.9rem; color:var(--c-grey); line-height:1.6; }

    /* OBJECTIFS */
    .objectives-list { list-style:none; display:grid; grid-template-columns:repeat(auto-fit,minmax(290px,1fr)); gap:1rem; }
    .objectives-list li { display:flex; gap:.75rem; align-items:flex-start; padding:1.2rem 1.4rem; background:var(--c-white); border-radius:var(--radius); border-left:4px solid var(--c-competences); box-shadow:var(--shadow); font-size:.94rem; }
    .objectives-list li::before { content:'✓'; color:var(--c-competences); font-weight:700; flex-shrink:0; margin-top:.1rem; }

    /* ACCORDÉON */
    .accordion { border-radius:var(--radius); overflow:hidden; box-shadow:var(--shadow-lg); }
    .accordion-item { border-bottom:1px solid var(--c-mid); }
    .accordion-item:last-child { border-bottom:none; }
    .accordion-trigger { width:100%; text-align:left; padding:1.3rem 1.6rem; background:var(--c-white); border:none; cursor:pointer; display:flex; justify-content:space-between; align-items:center; gap:1rem; font-family:var(--font-body); font-size:.97rem; font-weight:600; color:var(--c-dark); transition:background .2s; }
    .accordion-trigger:hover,.accordion-trigger:focus { background:var(--c-light); outline:2px solid var(--c-competences); outline-offset:-2px; }
    .accordion-trigger[aria-expanded="true"] { background:var(--c-dark); color:var(--c-white); }
    .accordion-tag { font-size:.72rem; font-weight:700; letter-spacing:.09em; text-transform:uppercase; padding:.22rem .7rem; border-radius:99px; background:var(--c-gouts); color:var(--c-dark); flex-shrink:0; }
    .accordion-trigger[aria-expanded="true"] .accordion-tag { background:rgba(215,244,102,.18); color:var(--c-gouts); }
    .accordion-icon { width:22px; height:22px; flex-shrink:0; transition:transform .3s ease; }
    .accordion-trigger[aria-expanded="true"] .accordion-icon { transform:rotate(45deg); }
    .accordion-panel { display:none; padding:0 1.6rem 1.6rem; background:#fafafe; }
    .accordion-panel.open { display:block; animation:fadeDown .22s ease; }
    @keyframes fadeDown { from{opacity:0;transform:translateY(-5px)} to{opacity:1;transform:translateY(0)} }
    .module-list { list-style:none; display:flex; flex-direction:column; gap:.55rem; padding-top:.5rem; }
    .module-list li { display:flex; gap:.6rem; font-size:.92rem; color:var(--c-text); }
    .module-list li::before { content:'→'; color:var(--c-talents); font-weight:700; flex-shrink:0; }

    /* INFO CARDS */
    .info-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:1.4rem; }
    .info-card { background:var(--c-white); border-radius:var(--radius); padding:1.75rem; box-shadow:var(--shadow); border-top:4px solid var(--c-besoins); }
    .info-card h3 { font-family:var(--font-display); font-size:1.1rem; color:var(--c-dark); margin-bottom:.75rem; }
    .info-card p,.info-card ul { font-size:.92rem; color:#444; }
    .info-card ul { list-style:none; }
    .info-card ul li::before { content:'• '; color:var(--c-besoins); font-weight:700; }

    /* FORMATRICE */
    #formatrice { background:linear-gradient(160deg,#f3eeff 0%,#eef8ff 100%); }
    .video-placeholder-inner { max-width:680px; margin:0 auto; background:var(--c-white); border-radius:var(--radius); border:2px dashed rgba(206,37,162,.25); padding:3.5rem 2rem; text-align:center; display:flex; flex-direction:column; align-items:center; gap:1rem; box-shadow:var(--shadow-lg); }
    .play-icon { width:60px; height:60px; background:var(--c-talents); border-radius:50%; display:flex; align-items:center; justify-content:center; box-shadow:0 4px 16px rgba(206,37,162,.35); }
    .video-placeholder-inner strong { color:var(--c-dark); font-size:1.1rem; font-family:var(--font-display); }
    .video-placeholder-inner p { color:var(--c-grey); font-size:.9rem; max-width:380px; }

    /* MODALITÉS */
    .modalities-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(175px,1fr)); gap:1.25rem; }
    .modality-card { text-align:center; padding:2rem 1.25rem; background:var(--c-white); border-radius:var(--radius); box-shadow:var(--shadow); border-bottom:3px solid var(--c-competences); }
    .modality-card .icon { font-size:2.2rem; margin-bottom:.65rem; }
    .modality-card h3 { font-size:.78rem; text-transform:uppercase; letter-spacing:.1em; color:var(--c-grey); margin-bottom:.4rem; font-family:var(--font-body); }
    .modality-card p { font-size:1rem; font-weight:600; color:var(--c-dark); }
    .tarif-highlight { font-size:1.9rem; font-family:var(--font-display); font-weight:700; color:var(--c-talents); }

    /* BOUTONS */
    .btn-download { display:inline-flex; align-items:center; gap:.65rem; padding:.85rem 1.6rem; border-radius:99px; font-weight:600; font-size:.94rem; text-decoration:none; transition:transform .15s,box-shadow .15s; cursor:pointer; }
    .btn-download:hover,.btn-download:focus { transform:translateY(-2px); box-shadow:0 8px 24px rgba(0,0,0,.12); }
    .btn-download--primary { background:var(--c-talents); color:#fff; }
    .btn-download--secondary { background:var(--c-white); color:var(--c-dark); border:2px solid var(--c-competences); }

    /* CARTE */
    .map-wrapper { border-radius:var(--radius); overflow:hidden; box-shadow:var(--shadow-lg); height:380px; }
    .map-wrapper iframe { width:100%; height:100%; border:none; }
    .map-address { margin-top:1rem; display:flex; align-items:flex-start; gap:.5rem; font-size:.95rem; }

    /* ACCESSIBILITÉ */
    .access-list { display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:1rem; list-style:none; }
    .access-list li { background:var(--c-white); border-radius:var(--radius); padding:1.2rem 1.4rem; font-size:.92rem; display:flex; gap:.7rem; align-items:flex-start; box-shadow:var(--shadow); border-left:4px solid var(--c-besoins); }

    /* DOWNLOAD */
    .download-grid { display:flex; flex-wrap:wrap; gap:1rem; }

    /* FOOTER */
    footer { background:var(--c-dark); color:rgba(255,255,255,.75); padding:3rem 1.5rem; font-size:.9rem; }
    .footer-inner { max-width:1100px; margin:0 auto; display:grid; grid-template-columns:1fr auto; gap:2rem; align-items:start; }
    footer h3 { font-family:var(--font-display); color:var(--c-gouts); margin-bottom:.75rem; font-size:1.1rem; }
    .footer-contact a { color:rgba(255,255,255,.9); text-decoration:none; display:block; margin-bottom:.3rem; }
    .footer-contact a:hover { color:var(--c-gouts); }
    .footer-links { display:flex; flex-direction:column; gap:.5rem; text-align:right; }
    .footer-links a { color:rgba(255,255,255,.55); text-decoration:none; font-size:.84rem; }
    .footer-links a:hover { color:var(--c-gouts); }
    .footer-bottom { max-width:1100px; margin:2rem auto 0; padding-top:1.5rem; border-top:1px solid rgba(255,255,255,.1); font-size:.78rem; color:rgba(255,255,255,.35); text-align:center; }

    @media(max-width:640px){
      .header-inner { grid-template-columns:1fr; }
      .logo-placeholder { margin:0 auto; }
      .footer-inner { grid-template-columns:1fr; }
      .footer-links { text-align:left; }
    }
    :focus-visible { outline:3px solid var(--c-talents); outline-offset:3px; }
  </style>
</head>

<body>
  <a class="skip-link" href="#main">Aller au contenu principal</a>

  <!-- HEADER -->
  <header role="banner">
    <div class="header-inner">
      <div class="logo-placeholder" aria-label="Logo Axelle Martinelli">AM</div>
      <div>
        <span class="badge">Formation professionnelle · 2 jours</span>
        <h1>Ikigai pour les <em>professionnels<br>de l'accompagnement</em></h1>
        <p class="accroche">Clarifiez votre positionnement grâce à la méthode Ikigai et intégrez-la dans votre pratique de manière éthique et opérationnelle.</p>
        <div class="header-meta">
          <span class="meta-chip">
            <svg width="15" height="15" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="4" width="18" height="18" rx="2"/><path d="M16 2v4M8 2v4M3 10h18"/></svg>
            2 – 3 juillet 2026
          </span>
          <span class="meta-chip">
            <svg width="15" height="15" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 22s-8-4.5-8-11.8A8 8 0 0 1 12 2a8 8 0 0 1 8 8.2c0 7.3-8 11.8-8 11.8z"/><circle cx="12" cy="10" r="3"/></svg>
            Nantes — 9 av. de Normandie
          </span>
          <span class="meta-chip">
            <svg width="15" height="15" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/></svg>
            14 heures
          </span>
          <span class="meta-chip">
            <svg width="15" height="15" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/></svg>
            495 € nets
          </span>
        </div>
      </div>
    </div>
  </header>

  <!-- NAV -->
  <nav class="sticky-nav" role="navigation" aria-label="Sections de la page">
    <div class="nav-inner">
      <a href="#objectifs">Objectifs</a>
      <a href="#programme">Programme</a>
      <a href="#public">Public</a>
      <a href="#modalites">Modalités</a>
      <a href="#formatrice">La formatrice</a>
      <a href="#lieu">Lieu</a>
      <a href="#documents">Documents</a>
      <a href="#contact">Contact</a>
    </div>
  </nav>

  <main id="main">

    <!-- OBJECTIFS -->
    <section id="objectifs" class="section">
      <div class="section-inner">
        <p class="section-label">Les 4 dimensions</p>
        <h2 class="section-title">L'Ikigai au service de votre pratique</h2>
        <p class="section-intro">Cette formation explore les quatre sphères constitutives de l'Ikigai pour vous aider à construire un positionnement professionnel aligné et durable.</p>
        <div class="spheres-grid">
          <div class="sphere-card sphere-card--gouts">
            <div class="sphere-icon">💚</div>
            <h3>Ce que vous aimez</h3>
            <p>Explorer vos goûts profonds et les activités qui vous procurent un sentiment de flow et d'épanouissement.</p>
          </div>
          <div class="sphere-card sphere-card--talents">
            <div class="sphere-icon">✨</div>
            <h3>Ce pour quoi vous êtes doué·e</h3>
            <p>Identifier vos talents naturels et vos compétences distinctives, ceux que les autres reconnaissent en vous.</p>
          </div>
          <div class="sphere-card sphere-card--comp">
            <div class="sphere-icon">🌍</div>
            <h3>Ce dont le monde a besoin</h3>
            <p>Articuler votre contribution unique à votre écosystème de clients et à la société au sens large.</p>
          </div>
          <div class="sphere-card sphere-card--besoins">
            <div class="sphere-icon">💎</div>
            <h3>Ce pour quoi vous pouvez être payé·e</h3>
            <p>Structurer un modèle économique viable en cohérence avec votre positionnement et votre valeur perçue.</p>
          </div>
        </div>
        <div style="margin-top:3rem;">
          <p class="section-label" style="margin-bottom:.75rem">À l'issue de la formation, vous serez capable de :</p>
          <ul class="objectives-list">
            <li>Définir les quatre dimensions de l'Ikigai et en expliquer les interactions.</li>
            <li>Compléter votre matrice Ikigai avec des éléments issus de votre expérience professionnelle.</li>
            <li>Structurer un positionnement professionnel intégrant valeur, cible et modèle économique.</li>
            <li>Identifier les écarts entre votre offre actuelle et votre alignement Ikigai.</li>
            <li>Adapter la méthode à une situation d'accompagnement dans un cadre éthique et structuré.</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- PROGRAMME -->
    <section id="programme" class="section section-alt">
      <div class="section-inner">
        <p class="section-label">Contenu détaillé</p>
        <h2 class="section-title">Programme de la formation</h2>
        <p class="section-intro">Une alternance structurée entre apports théoriques, travaux individuels et co-construction collective. 2 jours — 14 heures.</p>
        <div class="accordion" role="list">

          <div class="accordion-item" role="listitem">
            <button class="accordion-trigger" aria-expanded="false" aria-controls="p-j1a">
              <span>☀️ Jour 1 — Introduction & accueil</span>
              <span class="accordion-tag">Matin J1</span>
              <svg class="accordion-icon" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg>
            </button>
            <div id="p-j1a" class="accordion-panel" role="region">
              <ul class="module-list">
                <li>Présentation de la formatrice et des participant·es</li>
                <li>Icebreaker : première prise de contact avec les 4 sphères</li>
                <li>Recueil des attentes individuelles</li>
                <li>Présentation des objectifs et du déroulé des 2 jours</li>
              </ul>
            </div>
          </div>

          <div class="accordion-item" role="listitem">
            <button class="accordion-trigger" aria-expanded="false" aria-controls="p-j1b">
              <span>🔍 Jour 1 — Fondamentaux Ikigai</span>
              <span class="accordion-tag">Classe inversée</span>
              <svg class="accordion-icon" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg>
            </button>
            <div id="p-j1b" class="accordion-panel" role="region">
              <ul class="module-list">
                <li>Définition et origines du concept d'Ikigai</li>
                <li>Les 4 sphères et leurs interactions</li>
                <li>Mise en lien des dimensions : vers un équilibre de sens</li>
              </ul>
            </div>
          </div>

          <div class="accordion-item" role="listitem">
            <button class="accordion-trigger" aria-expanded="false" aria-controls="p-j1c">
              <span>🧭 Jour 1 — Exploration personnelle des sphères</span>
              <span class="accordion-tag">Travaux pratiques</span>
              <svg class="accordion-icon" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg>
            </button>
            <div id="p-j1c" class="accordion-panel" role="region">
              <ul class="module-list">
                <li>Goûts : cartographie des activités génératrices d'énergie</li>
                <li>Talents : identification des forces distinctives</li>
                <li>Contribution au monde : valeur apportée aux personnes accompagnées</li>
                <li>Rémunération & reconnaissance : analyse du modèle économique actuel</li>
                <li>Complétion de la matrice Ikigai personnelle</li>
                <li>Interview structurée en binôme + mise en commun collective</li>
              </ul>
            </div>
          </div>

          <div class="accordion-item" role="listitem">
            <button class="accordion-trigger" aria-expanded="false" aria-controls="p-j1d">
              <span>📊 Jour 1 — Analyse des écarts & conclusion</span>
              <span class="accordion-tag">Fin J1</span>
              <svg class="accordion-icon" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg>
            </button>
            <div id="p-j1d" class="accordion-panel" role="region">
              <ul class="module-list">
                <li>Analyse des premiers écarts perçus entre l'offre actuelle et l'Ikigai</li>
                <li>Modélisation experte et clarification conceptuelle</li>
                <li>Identification d'un apprentissage clé de la journée</li>
                <li>Ajustement personnel à approfondir avant le jour 2</li>
              </ul>
            </div>
          </div>

          <div class="accordion-item" role="listitem">
            <button class="accordion-trigger" aria-expanded="false" aria-controls="p-j2a">
              <span>🏗️ Jour 2 — Structuration du positionnement professionnel</span>
              <span class="accordion-tag">Matin J2</span>
              <svg class="accordion-icon" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg>
            </button>
            <div id="p-j2a" class="accordion-panel" role="region">
              <ul class="module-list">
                <li>Réactivation des acquis du jour 1</li>
                <li>Formulation d'une proposition de valeur claire et différenciante</li>
                <li>Clarification : cible / promesse / valeur perçue</li>
                <li>Analyse des écarts stratégiques : cohérence offre – alignement – modèle économique</li>
                <li>Identification des ajustements prioritaires à mettre en œuvre</li>
              </ul>
            </div>
          </div>

          <div class="accordion-item" role="listitem">
            <button class="accordion-trigger" aria-expanded="false" aria-controls="p-j2b">
              <span>🚀 Jour 2 — Transfert, plan d'action & engagement</span>
              <span class="accordion-tag">Après-midi J2</span>
              <svg class="accordion-icon" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg>
            </button>
            <div id="p-j2b" class="accordion-panel" role="region">
              <ul class="module-list">
                <li>Transfert vers la posture de facilitateur·rice : études de cas concrets</li>
                <li>Adaptation de la méthode Ikigai à ses propres contextes d'accompagnement</li>
                <li>Points de vigilance éthiques et méthodologiques</li>
                <li>Plan d'action 30 jours : définition d'un premier pas concret</li>
                <li>Évaluation à chaud + engagement personnel formalisé</li>
                <li>Remise de l'attestation de formation</li>
              </ul>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- PUBLIC -->
    <section id="public" class="section">
      <div class="section-inner">
        <p class="section-label">À qui s'adresse cette formation ?</p>
        <h2 class="section-title">Public visé & prérequis</h2>
        <p class="section-intro">Une formation conçue pour les professionnel·les qui accompagnent l'évolution des autres.</p>
        <div class="info-grid">
          <div class="info-card">
            <h3>👥 Public visé</h3>
            <ul>
              <li>Coachs</li>
              <li>Consultant·es en évolution professionnelle</li>
              <li>Formateur·rices</li>
              <li>Thérapeutes (en contexte professionnel)</li>
              <li>Entrepreneur·es individuel·les</li>
              <li>Spécialistes du bilan de compétences</li>
            </ul>
          </div>
          <div class="info-card">
            <h3>✅ Prérequis</h3>
            <p>Avoir accompagné au moins une personne dans un contexte professionnel ou entrepreneurial.</p>
            <p style="margin-top:.75rem;font-size:.88rem;color:var(--c-grey)">Un entretien préalable peut être proposé afin de vérifier l'adéquation entre vos besoins et le contenu de la formation.</p>
          </div>
          <div class="info-card">
            <h3>🔬 Méthodes pédagogiques</h3>
            <ul>
              <li>Classe inversée (capsule en amont)</li>
              <li>Apports théoriques structurés</li>
              <li>Travaux individuels guidés</li>
              <li>Interviews en binômes</li>
              <li>Brainwriting et co-construction</li>
              <li>Canvas Ikigai + grille d'analyse des écarts</li>
            </ul>
            <p style="margin-top:.75rem;font-size:.84rem;color:var(--c-grey)">Approche fondée sur l'andragogie : expérience – réflexion – conceptualisation – application.</p>
          </div>
          <div class="info-card">
            <h3>📋 Modalités d'évaluation</h3>
            <ul>
              <li>Questionnaire de positionnement en amont</li>
              <li>Évaluation formative tout au long de la formation</li>
              <li>Production d'un positionnement structuré + plan d'action</li>
              <li>Questionnaire de satisfaction à chaud</li>
              <li>Attestation de formation remise à l'issue</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- MODALITÉS -->
    <section id="modalites" class="section section-alt">
      <div class="section-inner">
        <p class="section-label">Informations pratiques</p>
        <h2 class="section-title">Modalités & tarif</h2>
        <p class="section-intro">Tout ce dont vous avez besoin pour vous inscrire en toute sérénité.</p>
        <div class="modalities-grid">
          <div class="modality-card">
            <div class="icon">📅</div>
            <h3>Dates</h3>
            <p>2 – 3 juillet 2026</p>
          </div>
          <div class="modality-card">
            <div class="icon">⏱️</div>
            <h3>Durée</h3>
            <p>2 jours — 14 h</p>
          </div>
          <div class="modality-card">
            <div class="icon">📍</div>
            <h3>Format</h3>
            <p>Présentiel<br><small style="color:var(--c-grey);font-weight:400">Distanciel possible en complément</small></p>
          </div>
          <div class="modality-card">
            <div class="icon">📝</div>
            <h3>Inscription</h3>
            <p>Jusqu'à 3 jours avant</p>
          </div>
          <div class="modality-card">
            <div class="icon">💳</div>
            <h3>Tarif</h3>
            <p class="tarif-highlight">495 €</p>
            <small style="color:var(--c-grey);font-size:.8rem">nets · 2 journées complètes</small>
          </div>
        </div>
      </div>
    </section>

    <!-- FORMATRICE -->
    <section id="formatrice" class="section">
      <div class="section-inner" style="text-align:center;">
        <p class="section-label">La formatrice</p>
        <h2 class="section-title">Axelle Martinelli</h2>
        <p class="section-intro" style="margin-left:auto;margin-right:auto;">Formatrice, coach en évolution professionnelle et consultante en bilans de compétences sur Nantes. Spécialiste de la méthode Ikigai, basée sur l'équilibre de vie et le sens au travail.</p>
        <div class="video-placeholder-inner">
          <div class="play-icon" aria-hidden="true">
            <svg width="26" height="26" fill="white" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
          </div>
          <strong>Vidéo de présentation à venir</strong>
          <p>Une vidéo YouTube sera intégrée ici prochainement. En attendant, n'hésitez pas à prendre contact directement.</p>
          <a href="mailto:axelle@coachevolution.fr" class="btn-download btn-download--primary" style="margin-top:.25rem;" aria-label="Envoyer un e-mail à Axelle Martinelli">
            ✉ Envoyer un e-mail à Axelle
          </a>
        </div>
      </div>
    </section>

    <!-- LIEU -->
    <section id="lieu" class="section section-alt">
      <div class="section-inner">
        <p class="section-label">Où se déroule la formation ?</p>
        <h2 class="section-title">Lieu de la formation</h2>
        <p class="section-intro">La formation se tient à Nantes, facilement accessible en transports en commun.</p>
        <div class="map-wrapper" role="region" aria-label="Carte — 9 avenue de Normandie, 44300 Nantes">
          <iframe
            title="Lieu de formation : 9 avenue de Normandie, 44300 Nantes"
            loading="lazy" allowfullscreen referrerpolicy="no-referrer-when-downgrade"
            src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2710.4!2d-1.5677!3d47.2097!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x4816093d0b80b1e5%3A0x1!2s9+Avenue+de+Normandie%2C+44300+Nantes!5e0!3m2!1sfr!2sfr!4v1680000000000">
          </iframe>
        </div>
        <p class="map-address">
          <svg width="18" height="18" fill="none" stroke="var(--c-talents)" stroke-width="2" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 22s-8-4.5-8-11.8A8 8 0 0 1 12 2a8 8 0 0 1 8 8.2c0 7.3-8 11.8-8 11.8z"/><circle cx="12" cy="10" r="3"/></svg>
          9 avenue de Normandie — 44300 Nantes
        </p>
      </div>
    </section>

    <!-- ACCESSIBILITÉ -->
    <section id="accessibilite" class="section">
      <div class="section-inner">
        <p class="section-label">Inclusion & RSE</p>
        <h2 class="section-title">Accessibilité de la formation</h2>
        <p class="section-intro">La formation peut être adaptée aux personnes en situation de handicap. Un échange individuel préalable permet d'identifier les besoins spécifiques.</p>
        <ul class="access-list" aria-label="Mesures d'accessibilité">
          <li>♿ Activités réalisables en position assise — compatible PMR</li>
          <li>👁️ Supports à contraste élevé — adaptés aux personnes malvoyantes et daltoniennes</li>
          <li>📖 Police sans empattement — supports accessibles aux personnes DYS</li>
          <li>🖥️ Documents numériques compatibles lecteurs d'écran</li>
          <li>📝 Supports écrits systématiques complétant l'oral</li>
          <li>💬 Entretien préalable individuel sur demande</li>
        </ul>
        <p style="margin-top:1.5rem;font-size:.9rem;color:var(--c-grey)">
          Pour toute question : <a href="mailto:axelle@coachevolution.fr" style="color:var(--c-talents)">axelle@coachevolution.fr</a> — <a href="tel:+33683191866" style="color:var(--c-talents)">06 83 19 18 66</a>
        </p>
        <p style="margin-top:.6rem;font-size:.9rem">
          ➜ <a href="accessibilite.html" style="color:var(--c-competences);text-decoration:underline">Consulter notre politique d'inclusion et de gestion du handicap</a>
        </p>
      </div>
    </section>

    <!-- DOCUMENTS -->
    <section id="documents" class="section section-alt">
      <div class="section-inner">
        <p class="section-label">Documents</p>
        <h2 class="section-title">Ressources à télécharger</h2>
        <p class="section-intro">Retrouvez ici tous les documents utiles pour préparer votre participation.</p>
        <div class="download-grid">
          <a href="programme.pdf" download class="btn-download btn-download--primary" aria-label="Télécharger le programme (PDF)">
            <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24" aria-hidden="true"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14,2 14,8 20,8"/><line x1="12" y1="12" x2="12" y2="18"/><polyline points="9,15 12,18 15,15"/></svg>
            Télécharger le programme
          </a>
        </div>
        <p style="margin-top:1.25rem;font-size:.85rem;color:var(--c-grey)">Le livret stagiaire sera transmis par e-mail après confirmation de votre inscription.</p>
      </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="section" style="background:linear-gradient(160deg,#f3eeff 0%,#eef8ff 100%);">
      <div class="section-inner" style="text-align:center;">
        <p class="section-label">Inscription & renseignements</p>
        <h2 class="section-title">Une question ? Inscrivez-vous !</h2>
        <p class="section-intro" style="margin-left:auto;margin-right:auto;">Axelle Martinelli est disponible pour répondre à toutes vos questions avant de vous lancer.</p>
        <a href="mailto:axelle@coachevolution.fr" class="btn-download btn-download--primary" style="font-size:1.05rem;padding:1rem 2.2rem;display:inline-flex;" aria-label="Envoyer un e-mail à Axelle Martinelli">
          ✉ axelle@coachevolution.fr
        </a>
        <p style="margin-top:1.25rem;font-size:.9rem;color:var(--c-grey)">ou par téléphone : <a href="tel:+33683191866" style="color:var(--c-talents);font-weight:600">06 83 19 18 66</a></p>
      </div>
    </section>

  </main>

  <!-- FOOTER -->
  <footer role="contentinfo">
    <div class="footer-inner">
      <div class="footer-contact">
        <h3>Contact</h3>
        <p><strong style="color:#fff">Axelle Martinelli</strong></p>
        <a href="mailto:axelle@coachevolution.fr">✉ axelle@coachevolution.fr</a>
        <a href="tel:+33683191866">📞 06 83 19 18 66</a>
        <p style="margin-top:.5rem;font-size:.83rem;color:rgba(255,255,255,.45)">Formatrice · Coach en évolution professionnelle<br>Consultante en bilans de compétences · Nantes</p>
      </div>
      <div class="footer-links">
        <a href="accessibilite.html">Politique d'inclusion & handicap</a>
        <a href="programme.pdf" download>Programme (PDF)</a>
        <a href="#main">↑ Haut de page</a>
      </div>
    </div>
    <div class="footer-bottom">
      <p>© 2026 Axelle Martinelli — Formation professionnelle · Tous droits réservés</p>
    </div>
  </footer>

  <script>
    document.querySelectorAll('.accordion-trigger').forEach(trigger => {
      trigger.addEventListener('click', () => {
        const panelId = trigger.getAttribute('aria-controls');
        const panel   = document.getElementById(panelId);
        const isOpen  = trigger.getAttribute('aria-expanded') === 'true';
        document.querySelectorAll('.accordion-trigger').forEach(t => {
          t.setAttribute('aria-expanded','false');
          const p = document.getElementById(t.getAttribute('aria-controls'));
          if(p) p.classList.remove('open');
        });
        if(!isOpen){ trigger.setAttribute('aria-expanded','true'); panel.classList.add('open'); }
      });
      trigger.addEventListener('keydown', e => {
        if(e.key==='Enter'||e.key===' '){ e.preventDefault(); trigger.click(); }
      });
    });
  </script>
</body>
</html>
