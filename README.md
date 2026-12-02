# VozdeN-sia
Site para relatos comunitários de Nísia Floresta
DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Voz de Nísia - Fiscalização e Zeladoria Comunitária</title>
  <style>
    :root {
      --bg-page: #0b0b0b;
      --bg-card: #121212;
      --bg-card-hover: #171717;
      --bg-input: #0e0e0e;
      --border-subtle: #262626;
      --border-red: #5c1d1d;
      --text-main: #f3f4f6;
      --text-muted: #9ca3af;
      --text-dim: #6b7280;
      --red-primary: #991b1b;
      --red-bright: #ef4444;
      --red-soft: #f87171;
      --amber: #eab308;
      --green: #22c55e;
      --radius-lg: 14px;
      --radius-md: 10px;
      --radius-pill: 9999px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      background-color: var(--bg-page);
      color: var(--text-main);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button, input, select, textarea {
      font-family: inherit;
      color: inherit;
    }

    .container {
      width: 100%;
      max-width: 760px;
      margin: 0 auto;
      padding: 0 16px;
    }

    /* Banner Modo Demonstração Local */
    .demo-banner {
      background-color: #450a0a;
      border-bottom: 1px solid #7f1d1d;
      color: #fecaca;
      font-size: 0.78rem;
      text-align: center;
      padding: 10px 16px;
      line-height: 1.4;
    }

    .demo-banner strong {
      color: #ffffff;
    }

    .demo-banner.hidden {
      display: none;
    }

    /* Navbar */
    .navbar {
      position: sticky;
      top: 0;
      z-index: 40;
      background: linear-gradient(180deg, #2d0a0a 0%, #1c0707 100%);
      border-bottom: 1px solid #3f1414;
      backdrop-filter: blur(8px);
    }

    .navbar-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 16px;
      max-width: 760px;
      margin: 0 auto;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      min-width: 0;
    }

    .brand-icon {
      font-size: 1.85rem;
      line-height: 1;
      flex-shrink: 0;
      filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.4));
    }

    .brand-text h1 {
      font-size: 1.15rem;
      font-weight: 800;
      color: #e5e7eb;
      letter-spacing: -0.01em;
      line-height: 1.2;
    }

    .brand-text p {
      font-size: 0.74rem;
      color: #a3a3a3;
      line-height: 1.25;
      margin-top: 2px;
    }

    .btn-report-top {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background-color: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.14);
      color: #f3f4f6;
      padding: 8px 14px;
      border-radius: var(--radius-md);
      font-size: 0.85rem;
      font-weight: 700;
      cursor: pointer;
      transition: background-color 0.2s, border-color 0.2s, transform 0.1s;
      flex-shrink: 0;
      text-align: center;
      line-height: 1.2;
    }

    .btn-report-top:hover {
      background-color: rgba(255, 255, 255, 0.14);
      border-color: rgba(255, 255, 255, 0.28);
    }

    .btn-report-top:active {
      transform: scale(0.98);
    }

    /* Hero Section */
    .hero {
      background: linear-gradient(180deg, #4b1212 0%, #2a0a0a 55%, #0b0b0b 100%);
      padding: 28px 0 24px;
      border-bottom: 1px solid #1f1f1f;
    }

    .hero h2 {
      font-size: 1.75rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: #e5e7eb;
      line-height: 1.2;
      margin-bottom: 10px;
    }

    .hero-desc {
      font-size: 0.95rem;
      color: #b8b8b8;
      margin-bottom: 24px;
      line-height: 1.45;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
    }

    .stat-card {
      background-color: #0e0e0e;
      border: 1px solid #262626;
      border-radius: var(--radius-lg);
      padding: 16px 8px;
      text-align: center;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    .stat-number {
      font-size: 1.55rem;
      font-weight: 800;
      line-height: 1;
    }

    .stat-number.red { color: #ef4444; }
    .stat-number.amber { color: #eab308; }
    .stat-number.green { color: #10b981; }

    .stat-label {
      font-size: 0.76rem;
      color: #a3a3a3;
      line-height: 1.3;
    }

    /* Filter Section */
    .filters-section {
      padding: 22px 0 18px;
    }

    .filters-heading {
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: #9ca3af;
      margin-bottom: 12px;
    }

    .status-tabs {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin-bottom: 18px;
    }

    @media (min-width: 640px) {
      .status-tabs {
        grid-template-columns: repeat(4, 1fr);
      }
    }

    .status-tab {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      background-color: #141414;
      border: 1px solid #262626;
      border-radius: var(--radius-md);
      padding: 10px 12px;
      font-size: 0.85rem;
      font-weight: 600;
      color: #d1d5db;
      cursor: pointer;
      transition: all 0.2s;
    }

    .status-tab:hover {
      border-color: #404040;
      background-color: #191919;
    }

    .status-tab.active {
      background: linear-gradient(135deg, #8b1d1d 0%, #6b1414 100%);
      border-color: #b91c1c;
      color: #ffffff;
    }

    .tab-left {
      display: flex;
      align-items: center;
      gap: 7px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
      flex-shrink: 0;
    }

    .dot-red { background-color: #dc2626; }
    .dot-amber { background-color: #ca8a04; }
    .dot-green { background-color: #16a34a; }

    .tab-count {
      background-color: rgba(0, 0, 0, 0.35);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: var(--radius-pill);
      padding: 2px 8px;
      font-size: 0.75rem;
      font-weight: 700;
      color: #d1d5db;
      flex-shrink: 0;
    }

    .status-tab.active .tab-count {
      background-color: rgba(0, 0, 0, 0.3);
      color: #ffffff;
    }

    .dropdown-box {
      background-color: #111111;
      border: 1px solid #262626;
      border-radius: var(--radius-lg);
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .select-input {
      width: 100%;
      background-color: #0b0b0b;
      border: 1px solid #2e2e2e;
      border-radius: var(--radius-md);
      padding: 11px 14px;
      font-size: 0.9rem;
      color: #e5e7eb;
      outline: none;
      cursor: pointer;
    }

    .select-input:focus {
      border-color: #991b1b;
    }

    .btn-clear-filters {
      align-self: center;
      background: none;
      border: none;
      color: #9ca3af;
      font-size: 0.85rem;
      text-decoration: underline;
      cursor: pointer;
      padding: 2px 8px;
      margin-top: 2px;
    }

    .btn-clear-filters:hover {
      color: #e5e7eb;
    }

    /* Admin Toolbar */
    .admin-bar {
      background-color: #1c1010;
      border: 1px solid #7f1d1d;
      border-radius: var(--radius-md);
      padding: 10px 14px;
      margin-bottom: 16px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      font-size: 0.82rem;
    }

    .admin-bar.hidden {
      display: none;
    }

    .admin-bar-actions {
      display: flex;
      gap: 8px;
    }

    .btn-sm {
      padding: 5px 10px;
      border-radius: 6px;
      font-size: 0.76rem;
      font-weight: 600;
      cursor: pointer;
      border: 1px solid #3f3f46;
      background: #18181b;
      color: #e4e4e7;
    }

    .btn-sm.danger {
      border-color: #7f1d1d;
      background: #450a0a;
      color: #fecaca;
    }

    /* Feed Cards */
    .feed-list {
      display: flex;
      flex-direction: column;
      gap: 18px;
      padding-bottom: 36px;
    }

    .report-card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      overflow: hidden;
      transition: border-color 0.2s;
    }

    .report-card:hover {
      border-color: #363636;
    }

    .card-image-wrap {
      width: 100%;
      height: 195px;
      background-color: #1a1a1a;
      overflow: hidden;
      position: relative;
    }

    .card-image-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .card-body {
      padding: 16px;
    }

    .card-badges {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 12px;
    }

    .badge-region {
      background-color: rgba(127, 29, 29, 0.25);
      border: 1px solid rgba(185, 28, 28, 0.45);
      color: #f87171;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      padding: 3px 9px;
      border-radius: 6px;
    }

    .badge-status {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 0.76rem;
      font-weight: 600;
      padding: 4px 10px;
      border-radius: var(--radius-pill);
      border: 1px solid transparent;
    }

    .badge-status.status-nao-notificado {
      background-color: rgba(127, 29, 29, 0.35);
      border-color: rgba(220, 38, 38, 0.4);
      color: #fca5a5;
    }

    .badge-status.status-em-andamento {
      background-color: rgba(113, 63, 18, 0.35);
      border-color: rgba(234, 179, 8, 0.4);
      color: #fde047;
    }

    .badge-status.status-resolvido {
      background-color: rgba(20, 83, 45, 0.35);
      border-color: rgba(34, 197, 94, 0.4);
      color: #86efac;
    }

    .card-title {
      font-size: 1.15rem;
      font-weight: 700;
      color: #e5e7eb;
      margin-bottom: 6px;
      line-height: 1.3;
    }

    .card-location {
      display: flex;
      align-items: flex-start;
      gap: 6px;
      font-size: 0.82rem;
      color: #9ca3af;
      margin-bottom: 10px;
    }

    .card-location .pin {
      flex-shrink: 0;
      font-size: 0.85rem;
    }

    .card-desc {
      font-size: 0.9rem;
      color: #c4c4c4;
      line-height: 1.48;
      margin-bottom: 14px;
    }

    .card-meta {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding-top: 10px;
      border-top: 1px solid #222222;
      font-size: 0.78rem;
      color: #737373;
    }

    .card-footer {
      background-color: #0e0e0e;
      border-top: 1px solid #222222;
      padding: 10px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .btn-confirm {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background-color: rgba(127, 29, 29, 0.2);
      border: 1px solid rgba(153, 27, 27, 0.6);
      color: #e5e7eb;
      padding: 6px 12px;
      border-radius: 8px;
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s;
    }

    .btn-confirm:hover {
      background-color: rgba(153, 27, 27, 0.35);
    }

    .btn-confirm.confirmed {
      background-color: #7f1d1d;
      border-color: #ef4444;
      color: #ffffff;
    }

    .card-category {
      font-size: 0.8rem;
      color: #9ca3af;
      text-align: center;
    }

    .btn-whatsapp {
      color: #f87171;
      font-size: 0.84rem;
      font-weight: 600;
      cursor: pointer;
      background: none;
      border: none;
      padding: 4px 2px;
    }

    .btn-whatsapp:hover {
      text-decoration: underline;
      color: #fca5a5;
    }

    .card-admin-controls {
      background-color: #181010;
      border-top: 1px dashed #4c1d1d;
      padding: 10px 16px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .card-admin-controls select {
      background-color: #0b0b0b;
      border: 1px solid #404040;
      border-radius: 6px;
      padding: 5px 8px;
      font-size: 0.78rem;
      color: #e5e7eb;
    }

    .empty-state {
      text-align: center;
      padding: 48px 20px;
      background-color: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      color: var(--text-muted);
    }

    /* Footer */
    .site-footer {
      margin-top: auto;
      background-color: #090909;
      border-top: 1px solid #1f1f1f;
      padding: 28px 16px 36px;
      text-align: center;
      font-size: 0.82rem;
      color: #9ca3af;
    }

    .site-footer p {
      margin-bottom: 8px;
      line-height: 1.45;
    }

    .site-footer strong {
      color: #e5e7eb;
    }

    .btn-admin-link {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: none;
      border: none;
      color: #9ca3af;
      font-size: 0.82rem;
      text-decoration: underline;
      cursor: pointer;
      margin-top: 8px;
    }

    .btn-admin-link:hover {
      color: #e5e7eb;
    }

    /* Modals */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background-color: rgba(0, 0, 0, 0.78);
      backdrop-filter: blur(3px);
      z-index: 100;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      overflow-y: auto;
    }

    .modal-overlay.open {
      display: flex;
    }

    .modal-box {
      width: 100%;
      max-width: 520px;
      background-color: #121212;
      border: 1px solid #2a2a2a;
      border-radius: 16px;
      overflow: hidden;
      box-shadow: 0 24px 48px rgba(0, 0, 0, 0.75);
      max-height: 92vh;
      display: flex;
      flex-direction: column;
    }

    .modal-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 18px 20px;
      border-bottom: 1px solid #222222;
    }

    .modal-header h3 {
      font-size: 1.15rem;
      font-weight: 700;
      color: #e5e7eb;
    }

    .btn-close-modal {
      background: none;
      border: none;
      color: #9ca3af;
      font-size: 1.4rem;
      line-height: 1;
      cursor: pointer;
      padding: 4px;
    }

    .btn-close-modal:hover {
      color: #ffffff;
    }

    .modal-body {
      padding: 18px 20px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .form-group label {
      font-size: 0.82rem;
      font-weight: 600;
      color: #d1d5db;
    }

    .form-control {
      width: 100%;
      background-color: #0b0b0b;
      border: 1px solid #2e2e2e;
      border-radius: var(--radius-md);
      padding: 11px 12px;
      font-size: 0.9rem;
      color: #e5e7eb;
      outline: none;
    }

    .form-control::placeholder {
      color: #6b7280;
    }

    .form-control:focus {
      border-color: #991b1b;
    }

    textarea.form-control {
      min-height: 90px;
      resize: vertical;
    }

    .file-upload-row {
      display: flex;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    .btn-choose-file {
      background-color: #7f1d1d;
      border: 1px solid #991b1b;
      color: #ffffff;
      padding: 8px 14px;
      border-radius: 8px;
      font-size: 0.84rem;
      font-weight: 600;
      cursor: pointer;
    }

    .btn-choose-file:hover {
      background-color: #991b1b;
    }

    .file-name-text {
      font-size: 0.84rem;
      color: #9ca3af;
      word-break: break-all;
    }

    .photo-preview {
      max-height: 140px;
      border-radius: 8px;
      object-fit: cover;
      border: 1px solid #2e2e2e;
      display: none;
    }

    .checkbox-box {
      display: flex;
      align-items: center;
      gap: 10px;
      background-color: #0e0e0e;
      border: 1px solid #262626;
      border-radius: var(--radius-md);
      padding: 12px 14px;
      cursor: pointer;
    }

    .checkbox-box input[type="checkbox"] {
      width: 17px;
      height: 17px;
      accent-color: #b91c1c;
      cursor: pointer;
    }

    .checkbox-box span {
      font-size: 0.86rem;
      color: #d1d5db;
    }

    .modal-footer {
      padding: 14px 20px 18px;
      border-top: 1px solid #222222;
      display: flex;
      align-items: center;
      justify-content: flex-end;
      gap: 10px;
    }

    .btn-cancel {
      background-color: transparent;
      border: 1px solid #333333;
      color: #d1d5db;
      padding: 10px 18px;
      border-radius: var(--radius-md);
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
    }

    .btn-cancel:hover {
      background-color: #1c1c1c;
    }

    .btn-submit {
      background-color: #7f1d1d;
      border: 1px solid #991b1b;
      color: #ffffff;
      padding: 10px 20px;
      border-radius: var(--radius-md);
      font-size: 0.9rem;
      font-weight: 700;
      cursor: pointer;
    }

    .btn-submit:hover {
      background-color: #991b1b;
    }

    /* Toast */
    .toast {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background-color: #18181b;
      border: 1px solid #3f3f46;
      color: #f4f4f5;
      padding: 10px 18px;
      border-radius: var(--radius-pill);
      font-size: 0.85rem;
      font-weight: 600;
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s;
      z-index: 200;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }
  </style>
</head>
<body>

  <!-- Banner de aviso do Modo Demonstração Local -->
  <div id="demoBanner" class="demo-banner">
    ⚠️ <strong>Modo Demonstração Local:</strong> configure suas chaves do Supabase no código para que todos os moradores vejam os relatos uns dos outros.
  </div>

  <!-- Cabeçalho fixo -->
  <header class="navbar">
    <div class="navbar-inner">
      <div class="brand">
        <div class="brand-icon" aria-hidden="true">📢</div>
        <div class="brand-text">
          <h1>Voz de Nísia</h1>
          <p>Painel Comunitário de Zeladoria • Nísia Floresta / RN</p>
        </div>
      </div>
      <button id="openReportModalBtn" class="btn-report-top" type="button">
        <span>+</span>
        <span>Fazer<br>Relato</span>
      </button>
    </div>
  </header>

  <!-- Seção Hero & Resumo -->
  <section class="hero">
    <div class="container">
      <h2>Fiscalize e melhore nossa cidade</h2>
      <p class="hero-desc">
      Espaço independente para os moradores de Nísia Floresta relatarem problemas de saneamento, ruas esburacadas, iluminação e serviços públicos.
      </p>

      <div class="stats-grid">
        <div class="stat-card">
          <div id="countNaoNotificados" class="stat-number red">0</div>
          <div class="stat-label">Não Notificados</div>
        </div>
        <div class="stat-card">
          <div id="countEmAndamento" class="stat-number amber">0</div>
          <div class="stat-label">Em Andamento /<br>Notificados</div>
        </div>
        <div class="stat-card">
          <div id="countResolvidos" class="stat-number green">0</div>
          <div class="stat-label">Já Resolvidos</div>
        </div>
      </div>
    </div>
  </section>

  <!-- Filtros -->
  <section class="filters-section">
    <div class="container">
      <div class="filters-heading">ACOMPANHAR POR SITUAÇÃO:</div>

      <div class="status-tabs">
        <button class="status-tab active" data-status="todos" type="button">
          <span class="tab-left"><span>📋</span> Todos</span>
          <span id="tabCountTodos" class="tab-count">0</span>
        </button>
        <button class="status-tab" data-status="nao-notificado" type="button">
          <span class="tab-left"><span class="dot dot-red"></span> Não Notificados</span>
          <span id="tabCountNaoNotificados" class="tab-count">0</span>
        </button>
        <button class="status-tab" data-status="em-andamento" type="button">
          <span class="tab-left"><span class="dot dot-amber"></span> Em Andamento</span>
          <span id="tabCountEmAndamento" class="tab-count">0</span>
        </button>
        <button class="status-tab" data-status="resolvido" type="button">
          <span class="tab-left"><span class="dot dot-green"></span> Resolvidos</span>
          <span id="tabCountResolvidos" class="tab-count">0</span>
        </button>
      </div>

      <div class="dropdown-box">
        <select id="filterRegion" class="select-input" aria-label="Filtrar por Bairro ou Região">
          <option value="">Todos os Bairros / Regiões</option>
        </select>

        <select id="filterCategory" class="select-input" aria-label="Filtrar por Categoria de Problema">
          <option value="">Todas as Categorias de Problema</option>
        </select>

        <button id="clearFiltersBtn" class="btn-clear-filters" type="button">Limpar filtros</button>
      </div>
    </div>
  </section>

  <!-- Lista de Relatos -->
  <main class="container">
    <div id="adminBar" class="admin-bar hidden">
      <span>🔓 <strong>Modo Administrador ativo</strong> — você pode alterar situações ou remover relatos.</span>
      <div class="admin-bar-actions">
        <button id="resetDemoBtn" class="btn-sm" type="button">Restaurar Exemplo</button>
        <button id="logoutAdminBtn" class="btn-sm danger" type="button">Sair do Admin</button>
      </div>
    </div>

    <div id="feedList" class="feed-list"></div>
  </main>

  <!-- Rodapé -->
  <footer class="site-footer">
    <div class="container">
      <p><strong>Voz de Nísia</strong> • Plataforma comunitária independente de cidadania.</p>
      <p>Este site não possui vínculo oficial com a Prefeitura de Nísia Floresta, CAERN ou órgãos estaduais.</p>
      <button id="openAdminModalBtn" class="btn-admin-link" type="button">🔐 Área do Admin</button>
    </div>
  </footer>

  <!-- Modal: Publicar Novo Relato -->
  <div id="reportModal" class="modal-overlay" role="dialog" aria-modal="true" aria-labelledby="reportModalTitle">
    <div class="modal-box">
      <div class="modal-header">
        <h3 id="reportModalTitle">Publicar Novo Relato</h3>
        <button id="closeReportModalBtn" class="btn-close-modal" type="button" aria-label="Fechar">✕</button>
      </div>

      <form id="reportForm" class="modal-body">
        <div class="form-group">
          <label for="inputTitle">Título resumido do problema *</label>
          <input id="inputTitle" class="form-control" type="text" required placeholder="Ex.: Cratera na entrada principal de Barreta" maxlength="100" />
        </div>

        <div class="form-group">
          <label for="inputRegion">Bairro / Região *</label>
          <select id="inputRegion" class="form-control" required>
            <option value="">Selecione...</option>
          </select>
        </div>

        <div class="form-group">
          <label for="inputCategory">Categoria *</label>
          <select id="inputCategory" class="form-control" required>
            <option value="">Selecione...</option>
          </select>
        </div>

        <div class="form-group">
          <label for="inputAddress">Endereço / Ponto de Referência *</label>
          <input id="inputAddress" class="form-control" type="text" required placeholder="Ex.: Próximo à pracinha / mercadinho" maxlength="140" />
        </div>

        <div class="form-group">
          <label for="inputDescription">Descrição do Problema *</label>
          <textarea id="inputDescription" class="form-control" required placeholder="Descreva há quanto tempo ocorre e como afeta os moradores..." maxlength="600"></textarea>
        </div>

        <div class="form-group">
          <label>Foto do Problema (Opcional)</label>
          <div class="file-upload-row">
            <input id="inputPhoto" type="file" accept="image/*" hidden />
            <button id="choosePhotoBtn" class="btn-choose-file" type="button">Escolher arquivo</button>
            <span id="photoFileName" class="file-name-text">Nenhum arquivo escolhido</span>
          </div>
          <img id="photoPreview" class="photo-preview" alt="Pré-visualização da foto" />
        </div>

        <label class="checkbox-box">
          <input id="inputAnonymous" type="checkbox" checked />
          <span>Publicar como anônimo (recomendado)</span>
        </label>

        <div id="authorNameGroup" class="form-group" style="display: none;">
          <label for="inputAuthor">Seu nome ou identificação da comunidade</label>
          <input id="inputAuthor" class="form-control" type="text" placeholder="Ex.: Morador do Centro ou Associação Comunitária" maxlength="60" />
        </div>

        <div class="modal-footer" style="padding: 14px 0 0; border-top: 1px solid #222222; margin-top: 4px;">
          <button id="cancelReportBtn" class="btn-cancel" type="button">Cancelar</button>
          <button class="btn-submit" type="submit">Enviar Relato</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Modal: Área do Admin -->
  <div id="adminModal" class="modal-overlay" role="dialog" aria-modal="true" aria-labelledby="adminModalTitle">
    <div class="modal-box" style="max-width: 400px;">
      <div class="modal-header">
        <h3 id="adminModalTitle">🔐 Área do Administrador</h3>
        <button id="closeAdminModalBtn" class="btn-close-modal" type="button" aria-label="Fechar">✕</button>
      </div>
      <form id="adminLoginForm" class="modal-body">
        <p style="font-size: 0.86rem; color: #9ca3af;">
          Acesse para atualizar o andamento dos relatos (<em>Não Notificado</em>, <em>Em Andamento</em>, <em>Resolvido</em>) ou moderar publicações.
        </p>
        <div class="form-group">
          <label for="adminPasswordInput">Senha de Administrador</label>
          <input id="adminPasswordInput" class="form-control" type="password" required placeholder="Digite a senha..." />
          <small style="color: #6b7280; font-size: 0.76rem;">Senha padrão de demonstração: <strong>admin123</strong></small>
        </div>
        <div class="modal-footer" style="padding: 12px 0 0; border-top: 1px solid #222222;">
          <button id="cancelAdminBtn" class="btn-cancel" type="button">Cancelar</button>
          <button class="btn-submit" type="submit">Entrar</button>
        </div>
      </form>
    </div>
  </div>

  <div id="toast" class="toast"></div>

  <script>
    // =========================================================================
    // CONFIGURAÇÃO OPCIONAL DO SUPABASE
    // Para compartilhar os relatos entre todos os moradores em tempo real,
    // preencha sua URL e ANON KEY do Supabase abaixo.
    // =========================================================================
    const SUPABASE_URL = "";
    const SUPABASE_ANON_KEY = "";
    const ADMIN_PASSWORD = "admin123";

    const REGIONS = [
      "Centro",
      "Praia de Barreta",
      "Praia de Búzios",
      "Praia de Camurupim",
      "Praia de Pirangi do Sul",
      "Praia de Tabatinga",
      "Lagoa de Arituba",
      "Lagoa do Bonfim",
      "Quilombo Capoeiras",
      "Alcaçuz",
      "Alto de Santana",
      "Boa Cica",
      "Campo de Santana",
      "Mazapas",
      "Morrinhos",
      "Timbó",
      "Tororó"
    ];

    const CATEGORIES = [
      "Saneamento / Esgoto",
      "Ruas e Buracos",
      "Iluminação Pública",
      "Coleta de Lixo",
      "Saúde / Postos",
      "Outros"
    ];

    const STATUS_MAP = {
      "nao-notificado": { label: "Não Notificado", dotClass: "dot-red" },
      "em-andamento": { label: "Em Andamento", dotClass: "dot-amber" },
      "resolvido": { label: "Resolvido", dotClass: "dot-green" }
    };

    const STORAGE_KEY = "voz_de_nisia_relatos_v1";
    const VOTES_KEY = "voz_de_nisia_votos_v1";

    // Imagens ilustrativas iniciais
    const INITIAL_REPORTS = [
      {
        id: "rep-1",
        title: "Ruas esburacadas",
        region: "Centro",
        badgeRegion: "CENTRO",
        category: "Ruas e Buracos",
        address: "Perto do supercop",
        description: "Há muito tempo existem buracos por perto, oque pode atrapalhar na locomoção de carros, motos etc",
        author: "Por: Morador de Centro (Anônimo)",
        date: "13/11/2026",
        status: "nao-notificado",
        confirmations: 2,
        image: "https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=900&q=75"
      },
      {
        id: "rep-2",
        title: "Esgoto a céu aberto escorrendo para a via",
        region: "Praia de Barreta",
        badgeRegion: "BARRETA",
        category: "Saneamento / Esgoto",
        address: "Rua do Pescador, próximo à descida da praia",
        description: "Forte odor no local há mais de duas semanas. Moradores e turistas têm dificuldade de transitar e há risco de contaminação.",
        author: "Por: Morador de Barreta (Anônimo)",
        date: "10/05/2026",
        status: "nao-notificado",
        confirmations: 14,
        image: "https://images.unsplash.com/photo-1515162816999-a0c47dc192f7?auto=format&fit=crop&w=900&q=75"
      },
      {
        id: "rep-3",
        title: "Via vicinal cheia de buracos e lama após chuvas",
        region: "Quilombo Capoeiras",
        badgeRegion: "QUILOMBO CAPOEIRAS",
        category: "Ruas e Buracos",
        address: "Estrada principal de acesso à comunidade",
        description: "Transporte escolar e vans não conseguem passar. Os buracos aumentaram muito e o tráfego de pedestres está comprometido.",
        author: "Por: Comunidade Capoeiras",
        date: "08/05/2026",
        status: "em-andamento",
        confirmations: 27,
        image: "https://images.unsplash.com/photo-1584463623578-9d2c79d6c2c8?auto=format&fit=crop&w=900&q=75"
      },
      {
        id: "rep-4",
        title: "Poste com lâmpada queimada há mais de 1 mês",
        region: "Centro",
        badgeRegion: "CENTRO",
        category: "Iluminação Pública",
        address: "Rua Coronel José de Araújo",
        description: "Trecho muito escuro no período da noite, gerando insegurança para quem volta do trabalho ou da escola.",
        author: "Por: Morador do Centro",
        date: "01/05/2026",
        status: "resolvido",
        confirmations: 9,
        image: "https://images.unsplash.com/photo-1509198397868-475647b2a1e5?auto=format&fit=crop&w=900&q=75"
      }
    ];

    // Estado da aplicação
    let reports = [];
    let votedIds = [];
    let activeStatusFilter = "todos";
    let isAdmin = false;
    let uploadedPhotoDataUrl = "";

    // Elementos do DOM
    const demoBanner = document.getElementById("demoBanner");
    const feedList = document.getElementById("feedList");
    const filterRegion = document.getElementById("filterRegion");
    const filterCategory = document.getElementById("filterCategory");
    const clearFiltersBtn = document.getElementById("clearFiltersBtn");
    const statusTabs = document.querySelectorAll(".status-tab");

    const reportModal = document.getElementById("reportModal");
    const reportForm = document.getElementById("reportForm");
    const inputRegion = document.getElementById("inputRegion");
    const inputCategory = document.getElementById("inputCategory");
    const inputPhoto = document.getElementById("inputPhoto");
    const choosePhotoBtn = document.getElementById("choosePhotoBtn");
    const photoFileName = document.getElementById("photoFileName");
    const photoPreview = document.getElementById("photoPreview");
    const inputAnonymous = document.getElementById("inputAnonymous");
    const authorNameGroup = document.getElementById("authorNameGroup");

    const adminModal = document.getElementById("adminModal");
    const adminLoginForm = document.getElementById("adminLoginForm");
    const adminBar = document.getElementById("adminBar");

    // Inicialização
    function init() {
      if (SUPABASE_URL && SUPABASE_ANON_KEY) {
        demoBanner.classList.add("hidden");
      }

      populateSelects();
      loadState();
      bindEvents();
      render();
    }

    function populateSelects() {
      REGIONS.forEach((region) => {
        const optFilter = new Option(region, region);
        filterRegion.add(optFilter);

        const optForm = new Option(region, region);
        inputRegion.add(optForm);
      });

      CATEGORIES.forEach((cat) => {
        const optFilter = new Option(cat, cat);
        filterCategory.add(optFilter);

        const optForm = new Option(cat, cat);
        inputCategory.add(optForm);
      });
    }

    function loadState() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        reports = saved ? JSON.parse(saved) : [...INITIAL_REPORTS];
        if (!saved) saveReports();
      } catch {
        reports = [...INITIAL_REPORTS];
      }

      try {
        const savedVotes = localStorage.getItem(VOTES_KEY);
        votedIds = savedVotes ? JSON.parse(savedVotes) : [];
      } catch {
        votedIds = [];
      }
    }

    function saveReports() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(reports));
      } catch {
        showToast("Armazenamento local cheio (tente uma foto menor).");
      }
    }

    function saveVotes() {
      localStorage.setItem(VOTES_KEY, JSON.stringify(votedIds));
    }

    function formatBadgeRegion(region) {
      return region.replace(/^Praia de\s+/i, "").toUpperCase();
    }

    function getFallbackImage(category) {
      const svgMap = {
        "Saneamento / Esgoto": "💧 Saneamento",
        "Ruas e Buracos": "🚧 Via / Buracos",
        "Iluminação Pública": "💡 Iluminação",
        "Coleta de Lixo": "🗑️ Coleta de Lixo",
        "Saúde / Postos": "🏥 Saúde",
        "Outros": "📢 Relato Comunitário"
      };
      const label = svgMap[category] || "📢 Voz de Nísia";
      const svg = `<svg xmlns='http://www.w3.org/2000/svg' width='800' height='400'><defs><linearGradient id='g' x1='0' y1='0' x2='1' y2='1'><stop offset='0%' stop-color='#2a0a0a'/><stop offset='100%' stop-color='#141414'/></linearGradient></defs><rect width='100%' height='100%' fill='url(#g)'/><text x='50%' y='50%' dominant-baseline='middle' text-anchor='middle' fill='#d1d5db' font-family='sans-serif' font-size='28' font-weight='700'>${label}</text></svg>`;
      return "data:image/svg+xml;charset=UTF-8," + encodeURIComponent(svg);
    }

    function render() {
      updateCounters();

      const selectedRegion = filterRegion.value;
      const selectedCategory = filterCategory.value;

      const filtered = reports.filter((item) => {
        const matchStatus = activeStatusFilter === "todos" || item.status === activeStatusFilter;
        const matchRegion = !selectedRegion || item.region === selectedRegion;
        const matchCategory = !selectedCategory || item.category === selectedCategory;
        return matchStatus && matchRegion && matchCategory;
      });

      feedList.innerHTML = "";

      if (filtered.length === 0) {
        feedList.innerHTML = `
          <div class="empty-state">
            <p style="font-size: 1.05rem; font-weight: 700; color: #e5e7eb; margin-bottom: 6px;">Nenhum relato encontrado</p>
            <p style="font-size: 0.88rem;">Tente limpar os filtros ou seja o primeiro a relatar um problema nessa região.</p>
          </div>
        `;
        return;
      }

      filtered.forEach((item) => {
        const statusInfo = STATUS_MAP[item.status] || STATUS_MAP["nao-notificado"];
        const isConfirmed = votedIds.includes(item.id);
        const imgSrc = item.image || getFallbackImage(item.category);
        const badgeText = item.badgeRegion || formatBadgeRegion(item.region);

        const card = document.createElement("article");
        card.className = "report-card";

        card.innerHTML = `
          <div class="card-image-wrap">
            <img src="${escapeAttr(imgSrc)}" alt="${escapeAttr(item.title)}" onerror="this.src='${getFallbackImage(item.category)}'" />
          </div>
          <div class="card-body">
            <div class="card-badges">
              <span class="badge-region">${escapeHtml(badgeText)}</span>
              <span class="badge-status status-${escapeAttr(item.status)}">
                <span class="dot ${statusInfo.dotClass}"></span>
                ${escapeHtml(statusInfo.label)}
              </span>
            </div>

            <h3 class="card-title">${escapeHtml(item.title)}</h3>

            <div class="card-location">
              <span class="pin" aria-hidden="true">📍</span>
              <span>${escapeHtml(item.address)}</span>
            </div>

            <p class="card-desc">${escapeHtml(item.description)}</p>

            <div class="card-meta">
              <span>${escapeHtml(item.author)}</span>
              <span>${escapeHtml(item.date)}</span>
            </div>
          </div>

          <div class="card-footer">
            <button class="btn-confirm ${isConfirmed ? "confirmed" : ""}" data-action="confirm" data-id="${escapeAttr(item.id)}" type="button">
              👍 Confirmar (${item.confirmations})
            </button>
            <span class="card-category">${escapeHtml(item.category)}</span>
            <button class="btn-whatsapp" data-action="whatsapp" data-id="${escapeAttr(item.id)}" type="button">
              WhatsApp
            </button>
          </div>

          ${isAdmin ? `
            <div class="card-admin-controls">
              <div style="display:flex; align-items:center; gap:8px;">
                <span style="font-size:0.76rem; color:#fca5a5;">Situação:</span>
                <select data-action="status-change" data-id="${escapeAttr(item.id)}">
                  <option value="nao-notificado" ${item.status === "nao-notificado" ? "selected" : ""}>Não Notificado</option>
                  <option value="em-andamento" ${item.status === "em-andamento" ? "selected" : ""}>Em Andamento</option>
                  <option value="resolvido" ${item.status === "resolvido" ? "selected" : ""}>Resolvido</option>
                </select>
              </div>
              <button class="btn-sm danger" data-action="delete" data-id="${escapeAttr(item.id)}" type="button">Excluir</button>
            </div>
          ` : ""}
        `;
        feedList.appendChild(card);
      });
    }

    function updateCounters() {
      const total = reports.length;
      const naoNotif = reports.filter((r) => r.status === "nao-notificado").length;
      const emAndamento = reports.filter((r) => r.status === "em-andamento").length;
      const resolvidos = reports.filter((r) => r.status === "resolvido").length;

      document.getElementById("countNaoNotificados").textContent = naoNotif;
      document.getElementById("countEmAndamento").textContent = emAndamento;
      document.getElementById("countResolvidos").textContent = resolvidos;

      document.getElementById("tabCountTodos").textContent = total;
      document.getElementById("tabCountNaoNotificados").textContent = naoNotif;
      document.getElementById("tabCountEmAndamento").textContent = emAndamento;
      document.getElementById("tabCountResolvidos").textContent = resolvidos;
    }

    function bindEvents() {
      // Abas de situação
      statusTabs.forEach((tab) => {
        tab.addEventListener("click", () => {
          statusTabs.forEach((t) => t.classList.remove("active"));
          tab.classList.add("active");
          activeStatusFilter = tab.dataset.status;
          render();
        });
      });

      // Dropdowns de filtro
      filterRegion.addEventListener("change", render);
      filterCategory.addEventListener("change", render);

      clearFiltersBtn.addEventListener("click", () => {
        activeStatusFilter = "todos";
        statusTabs.forEach((t) => t.classList.toggle("active", t.dataset.status === "todos"));
        filterRegion.value = "";
        filterCategory.value = "";
        render();
      });

      // Delegação de eventos nos cards
      feedList.addEventListener("click", (e) => {
        const btn = e.target.closest("[data-action]");
        if (!btn) return;

        const action = btn.dataset.action;
        const id = btn.dataset.id;
        const report = reports.find((r) => r.id === id);
        if (!report) return;

        if (action === "confirm") {
          const alreadyVoted = votedIds.includes(id);
          if (alreadyVoted) {
            votedIds = votedIds.filter((v) => v !== id);
            report.confirmations = Math.max(0, report.confirmations - 1);
          } else {
            votedIds.push(id);
            report.confirmations += 1;
            showToast("Confirmação registrada!");
          }
          saveVotes();
          saveReports();
          render();
        } else if (action === "whatsapp") {
          const statusLabel = STATUS_MAP[report.status]?.label || "";
          const text = `*Voz de Nísia — Relato Comunitário*\n\n` +
            `📌 *${report.title}*\n` +
            `📍 Região: ${report.region} (${report.address})\n` +
            `🏷️ Categoria: ${report.category}\n` +
            `🚦 Situação: ${statusLabel}\n` +
            `📝 ${report.description}\n` +
            `👍 Confirmações: ${report.confirmations}`;
          window.open(`https://wa.me/?text=${encodeURIComponent(text)}`, "_blank", "noopener");
        } else if (action === "delete" && isAdmin) {
          if (confirm("Tem certeza que deseja excluir este relato?")) {
            reports = reports.filter((r) => r.id !== id);
            saveReports();
            render();
            showToast("Relato removido.");
          }
        }
      });

      feedList.addEventListener("change", (e) => {
        const select = e.target.closest('select[data-action="status-change"]');
        if (!select || !isAdmin) return;
        const report = reports.find((r) => r.id === select.dataset.id);
        if (!report) return;
        report.status = select.value;
        saveReports();
        render();
        showToast("Situação atualizada!");
      });

      // Modal Novo Relato
      document.getElementById("openReportModalBtn").addEventListener("click", openReportModal);
      document.getElementById("closeReportModalBtn").addEventListener("click", closeReportModal);
      document.getElementById("cancelReportBtn").addEventListener("click", closeReportModal);

      reportModal.addEventListener("click", (e) => {
        if (e.target === reportModal) closeReportModal();
      });

      inputAnonymous.addEventListener("change", () => {
        authorNameGroup.style.display = inputAnonymous.checked ? "none" : "flex";
      });

      choosePhotoBtn.addEventListener("click", () => inputPhoto.click());

      inputPhoto.addEventListener("change", (e) => {
        const file = e.target.files[0];
        if (!file) {
          photoFileName.textContent = "Nenhum arquivo escolhido";
          photoPreview.style.display = "none";
          uploadedPhotoDataUrl = "";
          return;
        }
        photoFileName.textContent = file.name;
        compressImage(file, 900, 0.75, (dataUrl) => {
          uploadedPhotoDataUrl = dataUrl;
          photoPreview.src = dataUrl;
          photoPreview.style.display = "block";
        });
      });

      reportForm.addEventListener("submit", (e) => {
        e.preventDefault();
        const title = document.getElementById("inputTitle").value.trim();
        const region = inputRegion.value;
        const category = inputCategory.value;
        const address = document.getElementById("inputAddress").value.trim();
        const description = document.getElementById("inputDescription").value.trim();
        const isAnon = inputAnonymous.checked;
        const customAuthor = document.getElementById("inputAuthor").value.trim();

        if (!title || !region || !category || !address || !description) {
          showToast("Preencha todos os campos obrigatórios.");
          return;
        }

        const shortRegion = region.replace(/^Praia de\s+/i, "");
        const author = isAnon
          ? `Por: Morador de ${shortRegion} (Anônimo)`
          : `Por: ${customAuthor || `Morador de ${shortRegion}`}`;

        const now = new Date();
        const dateStr = now.toLocaleDateString("pt-BR");

        const newReport = {
          id: "rep-" + Date.now(),
          title,
          region,
          badgeRegion: formatBadgeRegion(region),
          category,
          address,
          description,
          author,
          date: dateStr,
          status: "nao-notificado",
          confirmations: 1,
          image: uploadedPhotoDataUrl || getFallbackImage(category)
        };

        reports.unshift(newReport);
        votedIds.push(newReport.id);
        saveReports();
        saveVotes();

        closeReportModal();
        render();
        showToast("Relato publicado com sucesso!");
      });

      // Modal Admin
      document.getElementById("openAdminModalBtn").addEventListener("click", () => {
        if (isAdmin) {
          window.scrollTo({ top: 0, behavior: "smooth" });
          return;
        }
        adminModal.classList.add("open");
        document.getElementById("adminPasswordInput").focus();
      });

      document.getElementById("closeAdminModalBtn").addEventListener("click", () => adminModal.classList.remove("open"));
      document.getElementById("cancelAdminBtn").addEventListener("click", () => adminModal.classList.remove("open"));
      adminModal.addEventListener("click", (e) => {
        if (e.target === adminModal) adminModal.classList.remove("open");
      });

      adminLoginForm.addEventListener("submit", (e) => {
        e.preventDefault();
        const pwd = document.getElementById("adminPasswordInput").value;
        if (pwd === ADMIN_PASSWORD) {
          isAdmin = true;
          adminModal.classList.remove("open");
          adminLoginForm.reset();
          adminBar.classList.remove("hidden");
          render();
          showToast("Modo administrador ativado.");
        } else {
          showToast("Senha incorreta.");
        }
      });

      document.getElementById("logoutAdminBtn").addEventListener("click", () => {
        isAdmin = false;
        adminBar.classList.add("hidden");
        render();
        showToast("Você saiu do modo administrador.");
      });

      document.getElementById("resetDemoBtn").addEventListener("click", () => {
        if (confirm("Restaurar os 4 relatos iniciais de demonstração?")) {
          reports = [...INITIAL_REPORTS];
          votedIds = [];
          saveReports();
          saveVotes();
          render();
          showToast("Dados restaurados.");
        }
      });
    }

    function openReportModal() {
      reportModal.classList.add("open");
    }

    function closeReportModal() {
      reportModal.classList.remove("open");
      reportForm.reset();
      photoFileName.textContent = "Nenhum arquivo escolhido";
      photoPreview.style.display = "none";
      uploadedPhotoDataUrl = "";
      authorNameGroup.style.display = "none";
    }

    function compressImage(file, maxWidth, quality, callback) {
      const reader = new FileReader();
      reader.onload = (event) => {
        const img = new Image();
        img.onload = () => {
          const canvas = document.createElement("canvas");
          let w = img.width;
          let h = img.height;
          if (w > maxWidth) {
            h = Math.round((h * maxWidth) / w);
            w = maxWidth;
          }
          canvas.width = w;
          canvas.height = h;
          const ctx = canvas.getContext("2d");
          ctx.drawImage(img, 0, 0, w, h);
          callback(canvas.toDataURL("image/jpeg", quality));
        };
        img.src = event.target.result;
      };
      reader.readAsDataURL(file);
    }

    let toastTimer;
    function showToast(message) {
      const toast = document.getElementById("toast");
      toast.textContent = message;
      toast.classList.add("show");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toast.classList.remove("show"), 2600);
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function escapeAttr(str) {
      return escapeHtml(str);
    }

    init();
  </script>
</body>
</html>
