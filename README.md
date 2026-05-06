[reading-progress-tracker.html](https://github.com/user-attachments/files/27454296/reading-progress-tracker.html)
# reader-tracker
Daily Reading Content
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Reading Progress Tracker</title>
  <link rel="preconnect" href="https://api.fontshare.com" />
  <link href="https://api.fontshare.com/v2/css?f[]=satoshi@400,500,700,900&display=swap" rel="stylesheet" />
  <style>
    /* Art direction: warm, calm reading dashboard for short-story discovery.
       Palette: neutral paper surfaces with teal accent for trust and focus.
       Typography: Satoshi for clarity and compact UI readability.
       Density: balanced, with cozy cards and generous breathing room. */

    :root, [data-theme="light"] {
      --text-xs: clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem);
      --text-sm: clamp(0.875rem, 0.8rem + 0.35vw, 1rem);
      --text-base: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);
      --text-lg: clamp(1.125rem, 1rem + 0.75vw, 1.5rem);
      --text-xl: clamp(1.5rem, 1.2rem + 1.25vw, 2.25rem);

      --space-1: 0.25rem;
      --space-2: 0.5rem;
      --space-3: 0.75rem;
      --space-4: 1rem;
      --space-5: 1.25rem;
      --space-6: 1.5rem;
      --space-8: 2rem;
      --space-10: 2.5rem;
      --space-12: 3rem;
      --space-16: 4rem;

      --color-bg: #f7f6f2;
      --color-surface: #f9f8f5;
      --color-surface-2: #fbfbf9;
      --color-surface-offset: #f3f0ec;
      --color-surface-dynamic: #e6e4df;
      --color-divider: #dcd9d5;
      --color-border: #d4d1ca;
      --color-text: #28251d;
      --color-text-muted: #66635d;
      --color-text-faint: #8f8c86;
      --color-text-inverse: #f9f8f4;
      --color-primary: #01696f;
      --color-primary-hover: #0c4e54;
      --color-primary-active: #0f3638;
      --color-primary-highlight: #cedcd8;
      --color-success: #437a22;
      --color-warning: #964219;
      --color-gold: #d19900;
      --radius-sm: 0.375rem;
      --radius-md: 0.5rem;
      --radius-lg: 0.75rem;
      --radius-xl: 1rem;
      --radius-full: 9999px;
      --shadow-sm: 0 1px 2px rgba(40,37,29,0.06);
      --shadow-md: 0 10px 24px rgba(40,37,29,0.08);
      --shadow-lg: 0 16px 36px rgba(40,37,29,0.12);
      --transition-interactive: 180ms cubic-bezier(0.16, 1, 0.3, 1);
      --font-body: 'Satoshi', Inter, system-ui, sans-serif;
      --font-display: 'Satoshi', Inter, system-ui, sans-serif;
    }

    [data-theme="dark"] {
      --color-bg: #171614;
      --color-surface: #1c1b19;
      --color-surface-2: #201f1d;
      --color-surface-offset: #22201d;
      --color-surface-dynamic: #2d2c2a;
      --color-divider: #262523;
      --color-border: #393836;
      --color-text: #e4e2dd;
      --color-text-muted: #b6b3ad;
      --color-text-faint: #8d8a84;
      --color-text-inverse: #171614;
      --color-primary: #4f98a3;
      --color-primary-hover: #66abb4;
      --color-primary-active: #1a626b;
      --color-primary-highlight: #313b3b;
      --color-success: #7fba59;
      --color-warning: #d1865a;
      --color-gold: #e8af34;
      --shadow-sm: 0 1px 2px rgba(0,0,0,0.2);
      --shadow-md: 0 10px 24px rgba(0,0,0,0.28);
      --shadow-lg: 0 16px 36px rgba(0,0,0,0.4);
    }

    * , *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { -webkit-text-size-adjust: none; text-size-adjust: none; scroll-behavior: smooth; }
    body {
      min-height: 100dvh;
      font-family: var(--font-body);
      font-size: var(--text-base);
      line-height: 1.6;
      color: var(--color-text);
      background:
        radial-gradient(circle at top right, color-mix(in oklab, var(--color-primary) 10%, transparent), transparent 22%),
        var(--color-bg);
    }
    img, svg { display: block; max-width: 100%; }
    button, input, select { font: inherit; color: inherit; }
    a, button, input, select {
      transition: color var(--transition-interactive), background var(--transition-interactive), border-color var(--transition-interactive), transform var(--transition-interactive), box-shadow var(--transition-interactive);
    }
    button { cursor: pointer; border: none; background: none; }
    :focus-visible { outline: 2px solid var(--color-primary); outline-offset: 3px; border-radius: var(--radius-sm); }
    .sr-only {
      position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px;
      overflow: hidden; clip: rect(0,0,0,0); white-space: nowrap; border: 0;
    }
    .skip-link {
      position: absolute; top: -100px; left: var(--space-4); z-index: 50;
      background: var(--color-primary); color: var(--color-text-inverse);
      padding: var(--space-3) var(--space-4); border-radius: var(--radius-md);
    }
    .skip-link:focus { top: var(--space-4); }

    .app-shell {
      display: grid;
      grid-template-columns: 280px 1fr;
      min-height: 100dvh;
    }
    .sidebar {
      background: color-mix(in oklab, var(--color-surface) 88%, var(--color-primary-highlight));
      border-right: 1px solid color-mix(in oklab, var(--color-text) 12%, transparent);
      padding: var(--space-6);
      display: flex;
      flex-direction: column;
      gap: var(--space-6);
      position: sticky;
      top: 0;
      height: 100dvh;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: var(--space-3);
    }
    .brand svg {
      width: 2.5rem;
      height: 2.5rem;
      color: var(--color-primary);
      flex: none;
    }
    .brand-copy strong {
      display: block;
      font-size: var(--text-sm);
      letter-spacing: 0.02em;
    }
    .brand-copy span {
      display: block;
      color: var(--color-text-muted);
      font-size: var(--text-xs);
    }
    .nav-list {
      display: grid;
      gap: var(--space-2);
      list-style: none;
    }
    .nav-link {
      display: flex;
      align-items: center;
      gap: var(--space-3);
      width: 100%;
      padding: var(--space-3) var(--space-4);
      border-radius: var(--radius-lg);
      color: var(--color-text-muted);
      text-align: left;
      min-height: 44px;
    }
    .nav-link:hover, .nav-link.is-active {
      background: var(--color-surface-2);
      color: var(--color-text);
      box-shadow: var(--shadow-sm);
    }
    .sidebar-card {
      background: var(--color-surface-2);
      border: 1px solid color-mix(in oklab, var(--color-text) 10%, transparent);
      border-radius: var(--radius-xl);
      padding: var(--space-4);
      box-shadow: var(--shadow-sm);
    }
    .sidebar-card h2 {
      font-size: var(--text-sm);
      margin-bottom: var(--space-2);
    }
    .sidebar-card p {
      font-size: var(--text-xs);
      color: var(--color-text-muted);
      max-width: 28ch;
    }

    .main {
      padding: var(--space-6);
      display: flex;
      flex-direction: column;
      gap: var(--space-6);
    }
    .topbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: var(--space-4);
      padding: var(--space-5);
      border-radius: var(--radius-xl);
      background: color-mix(in oklab, var(--color-surface) 82%, transparent);
      backdrop-filter: blur(8px);
      border: 1px solid color-mix(in oklab, var(--color-text) 10%, transparent);
      position: sticky;
      top: var(--space-4);
      z-index: 10;
    }
    .topbar h1 {
      font-size: var(--text-xl);
      line-height: 1.1;
      letter-spacing: -0.03em;
      margin-bottom: var(--space-1);
    }
    .topbar p {
      color: var(--color-text-muted);
      font-size: var(--text-sm);
      max-width: 58ch;
    }
    .topbar-actions {
      display: flex;
      align-items: center;
      gap: var(--space-3);
      flex-wrap: wrap;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: var(--space-2);
      min-height: 44px;
      padding: var(--space-3) var(--space-4);
      border-radius: var(--radius-full);
      font-size: var(--text-sm);
      font-weight: 700;
    }
    .btn-primary {
      background: var(--color-primary);
      color: var(--color-text-inverse);
      box-shadow: var(--shadow-sm);
    }
    .btn-primary:hover { background: var(--color-primary-hover); }
    .btn-secondary {
      background: var(--color-surface-2);
      color: var(--color-text);
      border: 1px solid color-mix(in oklab, var(--color-text) 12%, transparent);
    }
    .btn-secondary:hover { background: var(--color-surface-offset); }
    .btn-icon {
      width: 44px; height: 44px; padding: 0; border-radius: var(--radius-full);
      background: var(--color-surface-2);
      border: 1px solid color-mix(in oklab, var(--color-text) 12%, transparent);
    }

    .stats-grid, .content-grid, .stories-grid, .bookmarks-grid {
      display: grid;
      gap: var(--space-4);
    }
    .stats-grid { grid-template-columns: repeat(4, minmax(0, 1fr)); }
    .content-grid { grid-template-columns: minmax(0, 1.35fr) minmax(320px, 0.9fr); align-items: start; }
    .stories-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .bookmarks-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }

    .card {
      background: var(--color-surface);
      border: 1px solid color-mix(in oklab, var(--color-text) 10%, transparent);
      border-radius: var(--radius-xl);
      box-shadow: var(--shadow-sm);
      padding: var(--space-5);
    }
    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: start;
      gap: var(--space-4);
      margin-bottom: var(--space-4);
    }
    .card h2 {
      font-size: var(--text-lg);
      line-height: 1.2;
      letter-spacing: -0.02em;
    }
    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: var(--space-2);
      background: var(--color-primary-highlight);
      color: var(--color-primary-active);
      border-radius: var(--radius-full);
      padding: var(--space-1) var(--space-3);
      font-size: var(--text-xs);
      font-weight: 700;
    }
    .muted { color: var(--color-text-muted); }
    .tiny { font-size: var(--text-xs); }
    .metric {
      display: grid;
      gap: var(--space-2);
      align-content: start;
    }
    .metric strong {
      font-size: clamp(1.8rem, 1.4rem + 1.2vw, 2.4rem);
      line-height: 1;
      letter-spacing: -0.04em;
      font-variant-numeric: tabular-nums lining-nums;
    }
    .metric footer {
      color: var(--color-text-muted);
      font-size: var(--text-xs);
    }

    .streak-track {
      display: grid;
      grid-template-columns: repeat(14, 1fr);
      gap: var(--space-2);
      margin-top: var(--space-4);
    }
    .streak-day {
      aspect-ratio: 1;
      border-radius: var(--radius-md);
      background: var(--color-surface-offset);
      border: 1px solid color-mix(in oklab, var(--color-text) 7%, transparent);
      position: relative;
    }
    .streak-day.is-read { background: color-mix(in oklab, var(--color-success) 65%, var(--color-surface)); }
    .streak-day.is-today { outline: 2px solid var(--color-gold); outline-offset: 2px; }

    .filters {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: var(--space-3);
      margin-bottom: var(--space-4);
    }
    .field {
      display: grid;
      gap: var(--space-2);
    }
    .field label {
      font-size: var(--text-xs);
      color: var(--color-text-muted);
      font-weight: 700;
      letter-spacing: 0.02em;
      text-transform: uppercase;
    }
    .input, .select {
      min-height: 46px;
      border-radius: var(--radius-lg);
      border: 1px solid color-mix(in oklab, var(--color-text) 12%, transparent);
      background: var(--color-surface-2);
      padding: 0 var(--space-4);
    }

    .story-card {
      display: grid;
      gap: var(--space-3);
      padding: var(--space-4);
      border-radius: var(--radius-xl);
      background: var(--color-surface-2);
      border: 1px solid color-mix(in oklab, var(--color-text) 8%, transparent);
      min-height: 100%;
    }
    .story-card:hover { transform: translateY(-2px); box-shadow: var(--shadow-md); }
    .story-meta, .chip-row {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-2);
    }
    .chip {
      display: inline-flex;
      align-items: center;
      gap: var(--space-1);
      padding: var(--space-1) var(--space-3);
      border-radius: var(--radius-full);
      background: color-mix(in oklab, var(--color-primary) 10%, var(--color-surface));
      color: var(--color-text);
      font-size: var(--text-xs);
    }
    .story-actions {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-2);
      margin-top: auto;
    }
    .story-actions .btn {
      flex: 1 1 140px;
    }

    .progress-row {
      display: grid;
      gap: var(--space-2);
    }
    .progress-bar {
      width: 100%;
      height: 10px;
      border-radius: var(--radius-full);
      background: var(--color-surface-offset);
      overflow: hidden;
    }
    .progress-fill {
      height: 100%;
      border-radius: inherit;
      background: linear-gradient(90deg, var(--color-primary), color-mix(in oklab, var(--color-primary) 50%, var(--color-gold)));
    }

    .recommendation-card {
      display: grid;
      gap: var(--space-4);
      background: linear-gradient(180deg, color-mix(in oklab, var(--color-primary) 8%, var(--color-surface-2)), var(--color-surface));
    }
    .recommendation-list {
      display: grid;
      gap: var(--space-3);
    }
    .recommend-item {
      display: grid;
      gap: var(--space-1);
      padding: var(--space-3);
      border-radius: var(--radius-lg);
      background: color-mix(in oklab, var(--color-surface) 88%, transparent);
      border: 1px solid color-mix(in oklab, var(--color-text) 8%, transparent);
    }

    .section-stack { display: grid; gap: var(--space-4); }
    .empty-state {
      display: grid;
      place-items: start;
      gap: var(--space-3);
      background: color-mix(in oklab, var(--color-surface-2) 86%, transparent);
      border-radius: var(--radius-xl);
      padding: var(--space-5);
      border: 1px dashed color-mix(in oklab, var(--color-text) 16%, transparent);
    }

    .toast {
      position: fixed;
      right: var(--space-4);
      bottom: var(--space-4);
      padding: var(--space-3) var(--space-4);
      background: var(--color-text);
      color: var(--color-text-inverse);
      border-radius: var(--radius-full);
      box-shadow: var(--shadow-lg);
      opacity: 0;
      transform: translateY(10px);
      pointer-events: none;
    }
    .toast.is-visible {
      opacity: 1;
      transform: translateY(0);
    }

    @media (max-width: 1100px) {
      .app-shell { grid-template-columns: 1fr; }
      .sidebar {
        position: static;
        height: auto;
        border-right: none;
        border-bottom: 1px solid color-mix(in oklab, var(--color-text) 12%, transparent);
      }
      .stats-grid, .content-grid, .stories-grid, .bookmarks-grid { grid-template-columns: 1fr; }
    }

    @media (max-width: 720px) {
      .main, .sidebar { padding: var(--space-4); }
      .topbar {
        align-items: start;
        flex-direction: column;
      }
      .filters { grid-template-columns: 1fr; }
      .topbar-actions { width: 100%; }
      .topbar-actions > * { flex: 1 1 auto; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
      .story-card:hover { transform: none; }
    }
  </style>
</head>
<body>
  <a class="skip-link" href="#main-content">Skip to content</a>
  <div class="app-shell">
    <aside class="sidebar" aria-label="Primary navigation">
      <div class="brand">
        <svg viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="3" aria-label="StoryArc logo">
          <path d="M14 46c8-18 28-28 36-28" stroke-linecap="round"/>
          <path d="M14 46c10-3 24-4 36 4" stroke-linecap="round"/>
          <path d="M18 20v28" opacity="0.45"/>
          <path d="M50 18v32" opacity="0.45"/>
        </svg>
        <div class="brand-copy">
          <strong>StoryArc</strong>
          <span>Reading rhythm for short stories</span>
        </div>
      </div>

      <nav>
        <ul class="nav-list" role="list">
          <li><button class="nav-link is-active" data-nav="dashboard">Dashboard</button></li>
          <li><button class="nav-link" data-nav="library">Story library</button></li>
          <li><button class="nav-link" data-nav="bookmarks">Bookmarks</button></li>
          <li><button class="nav-link" data-nav="recommendations">Recommendations</button></li>
        </ul>
      </nav>

      <section class="sidebar-card" aria-labelledby="reading-goal-title">
        <h2 id="reading-goal-title">Today’s reading goal</h2>
        <p>Complete one focused 10-15 minute read to keep momentum and feed the recommendation engine.</p>
      </section>

      <section class="sidebar-card" aria-labelledby="genre-bias-title">
        <h2 id="genre-bias-title">Preference signals</h2>
        <p id="preference-summary">Bookmark stories and mark finishes to help StoryArc learn the moods and themes you return to most.</p>
      </section>
    </aside>

    <main class="main" id="main-content">
      <header class="topbar">
        <div>
          <h1>Interactive reading progress tracker</h1>
          <p>Track short-story progress, save favorites, protect your reading streak, and surface the next best 10-15 minute read from your own story catalog.</p>
        </div>
        <div class="topbar-actions">
          <button class="btn btn-secondary" id="markTodayBtn">Mark today as read</button>
          <button class="btn btn-primary" id="surpriseMeBtn">Surprise me</button>
          <button class="btn btn-icon" data-theme-toggle aria-label="Switch to dark mode" title="Toggle theme">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>
          </button>
        </div>
      </header>

      <section class="stats-grid" aria-label="Reading overview">
        <article class="card metric">
          <span class="eyebrow">Streak</span>
          <strong id="streakCount">0 days</strong>
          <footer id="streakMessage">Start your first streak today.</footer>
        </article>
        <article class="card metric">
          <span class="eyebrow">Finished</span>
          <strong id="completedCount">0</strong>
          <footer>Stories completed in your current library.</footer>
        </article>
        <article class="card metric">
          <span class="eyebrow">Bookmarks</span>
          <strong id="bookmarkCount">0</strong>
          <footer>Favorites saved for re-reading later.</footer>
        </article>
        <article class="card metric">
          <span class="eyebrow">Average read</span>
          <strong id="avgReadTime">0 min</strong>
          <footer>Estimated duration across your current picks.</footer>
        </article>
      </section>

      <section class="content-grid">
        <div class="section-stack">
          <section class="card" aria-labelledby="library-title" id="library-section">
            <div class="card-header">
              <div>
                <h2 id="library-title">Story library</h2>
                <p class="muted">Use filters to find quick reads by genre, theme, or length.</p>
              </div>
              <span class="tiny muted" id="libraryCountLabel">0 stories</span>
            </div>

            <div class="filters">
              <div class="field">
                <label for="searchInput">Search</label>
                <input class="input" id="searchInput" type="search" placeholder="Find by title or mood" />
              </div>
              <div class="field">
                <label for="genreFilter">Genre</label>
                <select class="select" id="genreFilter">
                  <option value="all">All genres</option>
                </select>
              </div>
              <div class="field">
                <label for="themeFilter">Theme</label>
                <select class="select" id="themeFilter">
                  <option value="all">All themes</option>
                </select>
              </div>
            </div>

            <div class="stories-grid" id="storiesGrid" aria-live="polite"></div>
          </section>

          <section class="card" aria-labelledby="bookmarks-title" id="bookmarks-section">
            <div class="card-header">
              <div>
                <h2 id="bookmarks-title">Bookmarked stories</h2>
                <p class="muted">Your saved favorites stay here for quick access.</p>
              </div>
            </div>
            <div class="bookmarks-grid" id="bookmarksGrid"></div>
          </section>
        </div>

        <div class="section-stack">
          <section class="card" aria-labelledby="streak-title">
            <div class="card-header">
              <div>
                <h2 id="streak-title">Reading streak</h2>
                <p class="muted">A simple 14-day view helps you see your rhythm at a glance.</p>
              </div>
            </div>
            <div class="progress-row">
              <div class="progress-bar" aria-hidden="true">
                <div class="progress-fill" id="goalFill" style="width: 0%"></div>
              </div>
              <p class="tiny muted" id="goalText">0% of your monthly consistency goal reached.</p>
            </div>
            <div class="streak-track" id="streakTrack"></div>
          </section>

          <section class="card recommendation-card" aria-labelledby="recommendations-title" id="recommendations-section">
            <div class="card-header">
              <div>
                <h2 id="recommendations-title">Next 10-15 minute reads</h2>
                <p class="muted">Recommendations adapt to the genres and themes you finish and bookmark most.</p>
              </div>
            </div>
            <div class="recommendation-list" id="recommendationList"></div>
          </section>
        </div>
      </section>
    </main>
  </div>

  <div class="toast" id="toast" role="status" aria-live="polite"></div>

  <script>
    const stories = [
      {
        id: 'moonlit-market',
        title: 'Moonlit Market Mystery',
        genre: 'Mystery',
        readTime: 12,
        progress: 80,
        completed: true,
        bookmarked: true,
        themes: ['Friendship', 'Community', 'Curiosity'],
        mood: 'Cozy',
        description: 'A market lantern goes missing the night before the village feast, and two friends follow a trail of clues through music, baskets, and whispered promises.'
      },
      {
        id: 'reef-postcard',
        title: 'The Reef Postcard',
        genre: 'Adventure',
        readTime: 14,
        progress: 45,
        completed: false,
        bookmarked: false,
        themes: ['Family', 'Ocean', 'Wonder'],
        mood: 'Hopeful',
        description: 'A child finds a postcard washed ashore and sets out to return it, learning the stories hidden in tides, shells, and old maps.'
      },
      {
        id: 'bell-before-rain',
        title: 'The Bell Before Rain',
        genre: 'Faith',
        readTime: 10,
        progress: 100,
        completed: true,
        bookmarked: true,
        themes: ['Prayer', 'Courage', 'Hope'],
        mood: 'Reflective',
        description: 'When a storm gathers over the hills, a young bell-ringer discovers how courage can sound like prayer shared at the right moment.'
      },
      {
        id: 'library-under-stairs',
        title: 'The Library Under the Stairs',
        genre: 'Fantasy',
        readTime: 15,
        progress: 35,
        completed: false,
        bookmarked: false,
        themes: ['Books', 'Imagination', 'Belonging'],
        mood: 'Wonder-filled',
        description: 'A hidden staircase opens to a tiny library where each borrowed book changes the color of the sky outside.'
      },
      {
        id: 'tawares-lantern',
        title: 'Taware’s Lantern Run',
        genre: 'Adventure',
        readTime: 11,
        progress: 100,
        completed: true,
        bookmarked: false,
        themes: ['Courage', 'Village life', 'Responsibility'],
        mood: 'Uplifting',
        description: 'A quick errand becomes a moonlit race when Taware must deliver a lantern before the path floods.'
      },
      {
        id: 'secret-mango-note',
        title: 'The Secret in the Mango Note',
        genre: 'Mystery',
        readTime: 13,
        progress: 20,
        completed: false,
        bookmarked: true,
        themes: ['Family', 'Secrets', 'Humor'],
        mood: 'Playful',
        description: 'A note tucked into a mango crate sends cousins across the neighborhood in search of a surprise no grown-up expects.'
      },
      {
        id: 'midnight-sewing-circle',
        title: 'The Midnight Sewing Circle',
        genre: 'Historical',
        readTime: 15,
        progress: 65,
        completed: false,
        bookmarked: false,
        themes: ['Craft', 'Resilience', 'Women'],
        mood: 'Tender',
        description: 'Three women stitch stories into a quilt while preparing a gift that will outlast a season of hardship.'
      },
      {
        id: 'little-boat-litany',
        title: 'Little Boat Litany',
        genre: 'Faith',
        readTime: 9,
        progress: 100,
        completed: true,
        bookmarked: true,
        themes: ['Prayer', 'Family', 'Peace'],
        mood: 'Gentle',
        description: 'A family caught waiting onshore turns their worry into a litany of hope as one small boat returns at sunset.'
      }
    ];

    const state = {
      theme: matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light',
      search: '',
      genre: 'all',
      themeFilter: 'all',
      history: [true, true, false, true, true, true, false, true, true, true, true, false, true, false]
    };

    const elements = {
      storiesGrid: document.getElementById('storiesGrid'),
      bookmarksGrid: document.getElementById('bookmarksGrid'),
      recommendationList: document.getElementById('recommendationList'),
      streakTrack: document.getElementById('streakTrack'),
      searchInput: document.getElementById('searchInput'),
      genreFilter: document.getElementById('genreFilter'),
      themeFilter: document.getElementById('themeFilter'),
      streakCount: document.getElementById('streakCount'),
      streakMessage: document.getElementById('streakMessage'),
      completedCount: document.getElementById('completedCount'),
      bookmarkCount: document.getElementById('bookmarkCount'),
      avgReadTime: document.getElementById('avgReadTime'),
      libraryCountLabel: document.getElementById('libraryCountLabel'),
      goalFill: document.getElementById('goalFill'),
      goalText: document.getElementById('goalText'),
      toast: document.getElementById('toast'),
      preferenceSummary: document.getElementById('preference-summary')
    };

    function setTheme(theme) {
      state.theme = theme;
      document.documentElement.setAttribute('data-theme', theme);
      const toggle = document.querySelector('[data-theme-toggle]');
      toggle.setAttribute('aria-label', `Switch to ${theme === 'dark' ? 'light' : 'dark'} mode`);
      toggle.innerHTML = theme === 'dark'
        ? '<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="5"/><path d="M12 1v2M12 21v2M4.22 4.22l1.42 1.42M18.36 18.36l1.42 1.42M1 12h2M21 12h2M4.22 19.78l1.42-1.42M18.36 5.64l1.42-1.42"/></svg>'
        : '<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>';
    }

    function showToast(message) {
      elements.toast.textContent = message;
      elements.toast.classList.add('is-visible');
      clearTimeout(showToast.timer);
      showToast.timer = setTimeout(() => elements.toast.classList.remove('is-visible'), 2200);
    }

    function getFilteredStories() {
      return stories.filter(story => {
        const query = state.search.trim().toLowerCase();
        const matchesSearch = !query || [story.title, story.description, story.genre, story.mood, ...story.themes].join(' ').toLowerCase().includes(query);
        const matchesGenre = state.genre === 'all' || story.genre === state.genre;
        const matchesTheme = state.themeFilter === 'all' || story.themes.includes(state.themeFilter);
        return matchesSearch && matchesGenre && matchesTheme;
      });
    }

    function getCurrentStreak() {
      let count = 0;
      for (let i = state.history.length - 1; i >= 0; i -= 1) {
        if (!state.history[i]) break;
        count += 1;
      }
      return count;
    }

    function getPreferenceProfile() {
      const scoreMap = new Map();
      stories.forEach(story => {
        let score = 0;
        if (story.completed) score += 3;
        if (story.bookmarked) score += 2;
        if (story.progress >= 50) score += 1;
        if (!score) return;
        [story.genre, ...story.themes].forEach(tag => scoreMap.set(tag, (scoreMap.get(tag) || 0) + score));
      });
      return [...scoreMap.entries()].sort((a, b) => b[1] - a[1]);
    }

    function getRecommendations() {
      const profile = getPreferenceProfile();
      const weighted = stories
        .filter(story => !story.completed)
        .map(story => {
          const tags = [story.genre, ...story.themes];
          const score = tags.reduce((sum, tag) => sum + (profile.find(entry => entry[0] === tag)?.[1] || 0), 0) + (story.bookmarked ? 2 : 0);
          return { story, score };
        })
        .sort((a, b) => b.score - a.score || a.story.readTime - b.story.readTime)
        .slice(0, 3);
      return weighted;
    }

    function renderStats() {
      const completed = stories.filter(story => story.completed).length;
      const bookmarked = stories.filter(story => story.bookmarked).length;
      const average = Math.round(stories.reduce((sum, story) => sum + story.readTime, 0) / stories.length);
      const streak = getCurrentStreak();
      const monthlyGoalPercent = Math.min(100, Math.round((state.history.filter(Boolean).length / 20) * 100));

      elements.completedCount.textContent = completed;
      elements.bookmarkCount.textContent = bookmarked;
      elements.avgReadTime.textContent = `${average} min`;
      elements.streakCount.textContent = `${streak} day${streak === 1 ? '' : 's'}`;
      elements.streakMessage.textContent = streak ? `You have read ${streak} days in a row.` : 'Start your first streak today.';
      elements.goalFill.style.width = `${monthlyGoalPercent}%`;
      elements.goalText.textContent = `${monthlyGoalPercent}% of your monthly consistency goal reached.`;

      const profile = getPreferenceProfile().slice(0, 3).map(([name]) => name).join(', ');
      elements.preferenceSummary.textContent = profile
        ? `Your strongest reading signals right now: ${profile}. Recommendations lean toward these patterns.`
        : 'Bookmark stories and mark finishes to help StoryArc learn the moods and themes you return to most.';
    }

    function renderStreakTrack() {
      elements.streakTrack.innerHTML = '';
      state.history.forEach((didRead, index) => {
        const day = document.createElement('div');
        day.className = `streak-day${didRead ? ' is-read' : ''}${index === state.history.length - 1 ? ' is-today' : ''}`;
        day.title = didRead ? 'Read on this day' : 'No reading logged';
        elements.streakTrack.appendChild(day);
      });
    }

    function storyCardTemplate(story, compact = false) {
      return `
        <article class="story-card">
          <div class="story-meta">
            <span class="eyebrow">${story.genre}</span>
            <span class="chip">${story.readTime} min</span>
            <span class="chip">${story.mood}</span>
          </div>
          <div>
            <h3 style="font-size: var(--text-lg); line-height:1.2; margin-bottom: var(--space-2);">${story.title}</h3>
            <p class="muted" style="font-size: var(--text-sm);">${story.description}</p>
          </div>
          <div class="chip-row">${story.themes.map(theme => `<span class="chip">${theme}</span>`).join('')}</div>
          ${compact ? '' : `
            <div class="progress-row">
              <div style="display:flex; justify-content:space-between; gap: var(--space-3); font-size: var(--text-xs); color: var(--color-text-muted);">
                <span>Progress</span>
                <span>${story.progress}%</span>
              </div>
              <div class="progress-bar"><div class="progress-fill" style="width:${story.progress}%"></div></div>
            </div>
          `}
          <div class="story-actions">
            <button class="btn btn-secondary" data-action="toggle-bookmark" data-story-id="${story.id}">${story.bookmarked ? 'Remove bookmark' : 'Bookmark'}</button>
            <button class="btn btn-primary" data-action="complete-story" data-story-id="${story.id}">${story.completed ? 'Completed' : 'Mark complete'}</button>
          </div>
        </article>
      `;
    }

    function renderStories() {
      const filtered = getFilteredStories();
      elements.libraryCountLabel.textContent = `${filtered.length} stor${filtered.length === 1 ? 'y' : 'ies'}`;

      if (!filtered.length) {
        elements.storiesGrid.innerHTML = `<div class="empty-state"><h3>No stories match those filters</h3><p class="muted">Try another genre, theme, or search phrase to widen the recommendation pool.</p></div>`;
        return;
      }

      elements.storiesGrid.innerHTML = filtered.map(story => storyCardTemplate(story)).join('');
    }

    function renderBookmarks() {
      const bookmarked = stories.filter(story => story.bookmarked);
      elements.bookmarksGrid.innerHTML = bookmarked.length
        ? bookmarked.map(story => storyCardTemplate(story, true)).join('')
        : `<div class="empty-state"><h3>No bookmarks yet</h3><p class="muted">Save a favorite story to build a personal shelf for quick re-reading.</p></div>`;
    }

    function renderRecommendations() {
      const recommendations = getRecommendations();
      elements.recommendationList.innerHTML = recommendations.length
        ? recommendations.map(({ story, score }, index) => `
            <article class="recommend-item">
              <div style="display:flex; justify-content:space-between; gap: var(--space-3); align-items:start;">
                <div>
                  <p class="tiny muted">Pick ${index + 1}</p>
                  <h3 style="font-size: var(--text-base); line-height:1.2;">${story.title}</h3>
                </div>
                <span class="chip">Match ${Math.max(68, Math.min(97, score * 6))}%</span>
              </div>
              <p class="muted tiny">Best fit because it echoes ${story.genre.toLowerCase()} and themes like ${story.themes.slice(0,2).join(' and ').toLowerCase()}.</p>
              <div class="chip-row">
                <span class="chip">${story.readTime} min</span>
                <span class="chip">${story.mood}</span>
              </div>
            </article>
          `).join('')
        : `<div class="empty-state"><h3>You finished everything</h3><p class="muted">Add more short stories to keep personalized recommendations flowing.</p></div>`;
    }

    function populateFilters() {
      const genres = [...new Set(stories.map(story => story.genre))];
      const themes = [...new Set(stories.flatMap(story => story.themes))];
      genres.forEach(genre => elements.genreFilter.insertAdjacentHTML('beforeend', `<option value="${genre}">${genre}</option>`));
      themes.forEach(theme => elements.themeFilter.insertAdjacentHTML('beforeend', `<option value="${theme}">${theme}</option>`));
    }

    function updateAll() {
      renderStats();
      renderStreakTrack();
      renderStories();
      renderBookmarks();
      renderRecommendations();
    }

    document.addEventListener('click', event => {
      const action = event.target.closest('[data-action]');
      if (action) {
        const story = stories.find(item => item.id === action.dataset.storyId);
        if (!story) return;
        if (action.dataset.action === 'toggle-bookmark') {
          story.bookmarked = !story.bookmarked;
          showToast(story.bookmarked ? `${story.title} bookmarked.` : `${story.title} removed from bookmarks.`);
        }
        if (action.dataset.action === 'complete-story') {
          story.completed = true;
          story.progress = 100;
          state.history[state.history.length - 1] = true;
          showToast(`${story.title} marked complete.`);
        }
        updateAll();
      }

      const nav = event.target.closest('[data-nav]');
      if (nav) {
        document.querySelectorAll('.nav-link').forEach(link => link.classList.toggle('is-active', link === nav));
        const map = {
          dashboard: window.scrollTo({ top: 0, behavior: 'smooth' }),
          library: document.getElementById('library-section').scrollIntoView({ behavior: 'smooth', block: 'start' }),
          bookmarks: document.getElementById('bookmarks-section').scrollIntoView({ behavior: 'smooth', block: 'start' }),
          recommendations: document.getElementById('recommendations-section').scrollIntoView({ behavior: 'smooth', block: 'start' })
        };
      }
    });

    elements.searchInput.addEventListener('input', e => {
      state.search = e.target.value;
      renderStories();
    });
    elements.genreFilter.addEventListener('change', e => {
      state.genre = e.target.value;
      renderStories();
    });
    elements.themeFilter.addEventListener('change', e => {
      state.themeFilter = e.target.value;
      renderStories();
    });

    document.getElementById('markTodayBtn').addEventListener('click', () => {
      state.history[state.history.length - 1] = true;
      renderStats();
      renderStreakTrack();
      showToast('Today added to your reading streak.');
    });

    document.getElementById('surpriseMeBtn').addEventListener('click', () => {
      const picks = getRecommendations();
      if (!picks.length) return;
      const pick = picks[Math.floor(Math.random() * picks.length)].story;
      state.search = pick.title;
      elements.searchInput.value = pick.title;
      renderStories();
      document.getElementById('library-section').scrollIntoView({ behavior: 'smooth', block: 'start' });
      showToast(`Try ${pick.title} next.`);
    });

    document.querySelector('[data-theme-toggle]').addEventListener('click', () => {
      setTheme(state.theme === 'dark' ? 'light' : 'dark');
    });

    setTheme(state.theme);
    populateFilters();
    updateAll();
  </script>
</body>
</html>
