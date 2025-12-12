<script>
  // Game data - Hungarian Cluedo
  const suspects = [
    { id: 'green', name: 'Green', color: '#228B22' },
    { id: 'mustard', name: 'Mustard', color: '#FFD700' },
    { id: 'peacock', name: 'Peacock', color: '#4169E1' },
    { id: 'plum', name: 'Plum', color: '#8B008B' },
    { id: 'scarlett', name: 'Scarlett', color: '#DC143C' },
    { id: 'white', name: 'White', color: '#F5F5F5' }
  ];

  const weapons = [
    { id: 'candlestick', name: 'Gyertyatartó', icon: '🕯️' },
    { id: 'dagger', name: 'Tőr', icon: '🗡️' },
    { id: 'leadpipe', name: 'Ólmosbot', icon: '🔧' },
    { id: 'revolver', name: 'Revolver', icon: '🔫' },
    { id: 'rope', name: 'Kötél', icon: '🪢' },
    { id: 'wrench', name: 'Csavarkulcs', icon: '🔩' }
  ];

  const rooms = [
    { id: 'ballroom', name: 'Bálterem', icon: '💃' },
    { id: 'billiard', name: 'Billiárdszoba', icon: '🎱' },
    { id: 'conservatory', name: 'Télkert', icon: '🌿' },
    { id: 'dining', name: 'Ebédlő', icon: '🍽️' },
    { id: 'hall', name: 'Hall', icon: '🚪' },
    { id: 'kitchen', name: 'Konyha', icon: '🍳' },
    { id: 'library', name: 'Könyvtár', icon: '📚' },
    { id: 'lounge', name: 'Társalgó', icon: '🛋️' },
    { id: 'study', name: 'Dolgozószoba', icon: '📝' }
  ];

  // Game state
  let gameStarted = $state(false);
  let players = $state([
    { name: '', active: true },
    { name: '', active: true },
    { name: '', active: false },
    { name: '', active: false },
    { name: '', active: false },
    { name: '', active: false }
  ]);
  let myPlayerIndex = $state(0);

  // Tracking grid - marks[category][itemId][playerIndex] = mark ('', '✓', '?', '✗')
  let marks = $state({
    suspects: {},
    weapons: {},
    rooms: {}
  });

  // Menu state for mark selection
  let activeMenu = $state(null); // { category, itemId, playerIndex, x, y }

  // Initialize marks structure
  function initializeMarks() {
    const activePlayers = players.filter(p => p.active && p.name.trim());

    marks = {
      suspects: {},
      weapons: {},
      rooms: {}
    };

    suspects.forEach(s => {
      marks.suspects[s.id] = activePlayers.map(() => '');
    });
    weapons.forEach(w => {
      marks.weapons[w.id] = activePlayers.map(() => '');
    });
    rooms.forEach(r => {
      marks.rooms[r.id] = activePlayers.map(() => '');
    });
  }

  // Get active players
  let activePlayers = $derived(players.filter(p => p.active && p.name.trim()));

  // Start game
  function startGame() {
    if (activePlayers.length >= 2) {
      initializeMarks();
      gameStarted = true;
    }
  }

  // Reset game
  function resetGame() {
    gameStarted = false;
    players = [
      { name: '', active: true },
      { name: '', active: true },
      { name: '', active: false },
      { name: '', active: false },
      { name: '', active: false },
      { name: '', active: false }
    ];
    myPlayerIndex = 0;
    marks = { suspects: {}, weapons: {}, rooms: {} };
  }

  // Open mark selection menu
  function openMenu(event, category, itemId, playerIndex) {
    const rect = event.target.getBoundingClientRect();
    const menuHeight = 200; // Approximate menu height
    const spaceBelow = window.innerHeight - rect.bottom;
    const openAbove = spaceBelow < menuHeight + 20;

    activeMenu = {
      category,
      itemId,
      playerIndex,
      x: rect.left + rect.width / 2,
      y: openAbove ? rect.top - 4 : rect.bottom + 4,
      above: openAbove
    };
  }

  // Close menu
  function closeMenu() {
    activeMenu = null;
  }

  // Set mark from menu selection
  function setMark(newMark) {
    if (!activeMenu) return;

    const { category, itemId, playerIndex } = activeMenu;
    const currentMark = marks[category][itemId][playerIndex];

    // If removing a checkmark, clear the auto-X marks from other players
    if (currentMark === '✓' && newMark !== '✓') {
      marks[category][itemId] = marks[category][itemId].map((m, i) => {
        if (i === playerIndex) return newMark;
        // Clear auto-X marks (only if they were X)
        if (m === '✗') return '';
        return m;
      });
    }
    // If setting checkmark, auto-X all other players
    else if (newMark === '✓') {
      marks[category][itemId] = marks[category][itemId].map((m, i) =>
        i === playerIndex ? '✓' : '✗'
      );
    }
    // Otherwise just set the mark normally
    else {
      marks[category][itemId][playerIndex] = newMark;
    }

    closeMenu();
  }

  // Handle click outside to close menu
  function handleGlobalClick(event) {
    if (activeMenu && !event.target.closest('.mark-menu') && !event.target.closest('.mark-cell')) {
      closeMenu();
    }
  }

  // Check if row is eliminated (someone has ✓)
  function isRowEliminated(category, itemId) {
    return marks[category]?.[itemId]?.includes('✓') || false;
  }

  // Get mark class
  function getMarkClass(mark) {
    if (mark === '✓') return 'mark-check';
    if (mark === '?') return 'mark-question';
    if (mark === '✗') return 'mark-x';
    return '';
  }
</script>

<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
<main class="cluedo-app" onclick={handleGlobalClick}>
  <div class="paper-texture"></div>

  {#if !gameStarted}
    <!-- SETUP SCREEN -->
    <div class="setup-screen">
      <header class="title-header">
        <div class="ornament left"></div>
        <h1>CLUEDO</h1>
        <p class="subtitle">Nyomozói Jegyzetfüzet</p>
        <div class="ornament right"></div>
      </header>

      <div class="setup-card">
        <h2>Játékosok</h2>
        <p class="hint">Add meg a játékosok neveit (min. 2, max. 6)</p>

        <div class="players-grid">
          {#each players as player, i (i)}
            <div class="player-input-row" class:inactive={!player.active}>
              <button
                class="toggle-btn"
                class:active={player.active}
                onclick={() => {
                  if (i >= 2) players[i].active = !players[i].active;
                }}
                disabled={i < 2}
              >
                {i + 1}
              </button>

              <input
                type="text"
                placeholder="Játékos {i + 1} neve..."
                bind:value={player.name}
                disabled={!player.active}
                maxlength="12"
              />

              <button
                class="me-btn"
                class:selected={myPlayerIndex === i && player.active}
                onclick={() => { if (player.active) myPlayerIndex = i; }}
                disabled={!player.active}
                title="Én vagyok"
              >
                👤
              </button>
            </div>
          {/each}
        </div>

        <div class="legend-box">
          <h3>Jelölések</h3>
          <div class="legend-items">
            <span><span class="mark mark-check">✓</span> Nála van</span>
            <span><span class="mark mark-question">?</span> Lehet nála</span>
            <span><span class="mark mark-x">✗</span> Nincs nála</span>
          </div>
        </div>

        <button
          class="start-btn"
          onclick={startGame}
          disabled={activePlayers.length < 2}
        >
          Nyomozás Indítása
        </button>
      </div>

      <div class="magnifying-glass"></div>
    </div>
  {:else}
    <!-- GAME SCREEN -->
    <div class="game-screen">
      <header class="game-header">
        <button class="back-btn" onclick={resetGame}>← Vissza</button>
        <h1>CLUEDO</h1>
        <span class="player-badge">🔍 {activePlayers[myPlayerIndex]?.name || 'Detektív'}</span>
      </header>

      <div class="tracking-container">
        <!-- KI? - SUSPECTS -->
        <section class="tracking-block suspects-block">
          <h2 class="block-title">
            <span class="icon">🎭</span>
            Ki?
          </h2>

          <div class="tracking-table">
            <div class="table-header">
              <div class="item-col"></div>
              {#each activePlayers as player, i (i)}
                <div class="player-col" class:me={i === myPlayerIndex}>
                  {player.name.substring(0, 4)}
                </div>
              {/each}
            </div>

            {#each suspects as suspect (suspect.id)}
              <div
                class="table-row"
                class:eliminated={isRowEliminated('suspects', suspect.id)}
              >
                <div class="item-col">
                  <span
                    class="suspect-dot"
                    style="background-color: {suspect.color}; {suspect.id === 'white' ? 'border: 1px solid #333;' : ''}"
                  ></span>
                  {suspect.name}
                </div>
                {#each activePlayers as _, playerIdx (playerIdx)}
                  <button
                    class="mark-cell {getMarkClass(marks.suspects[suspect.id]?.[playerIdx])}"
                    onclick={(e) => openMenu(e, 'suspects', suspect.id, playerIdx)}
                  >
                    {marks.suspects[suspect.id]?.[playerIdx] || ''}
                  </button>
                {/each}
              </div>
            {/each}
          </div>
        </section>

        <!-- MIVEL? - WEAPONS -->
        <section class="tracking-block weapons-block">
          <h2 class="block-title">
            <span class="icon">⚔️</span>
            Mivel?
          </h2>

          <div class="tracking-table">
            <div class="table-header">
              <div class="item-col"></div>
              {#each activePlayers as player, i (i)}
                <div class="player-col" class:me={i === myPlayerIndex}>
                  {player.name.substring(0, 4)}
                </div>
              {/each}
            </div>

            {#each weapons as weapon (weapon.id)}
              <div
                class="table-row"
                class:eliminated={isRowEliminated('weapons', weapon.id)}
              >
                <div class="item-col">
                  <span class="item-icon">{weapon.icon}</span>
                  {weapon.name}
                </div>
                {#each activePlayers as _, playerIdx (playerIdx)}
                  <button
                    class="mark-cell {getMarkClass(marks.weapons[weapon.id]?.[playerIdx])}"
                    onclick={(e) => openMenu(e, 'weapons', weapon.id, playerIdx)}
                  >
                    {marks.weapons[weapon.id]?.[playerIdx] || ''}
                  </button>
                {/each}
              </div>
            {/each}
          </div>
        </section>

        <!-- HOL? - ROOMS -->
        <section class="tracking-block rooms-block">
          <h2 class="block-title">
            <span class="icon">🏠</span>
            Hol?
          </h2>

          <div class="tracking-table">
            <div class="table-header">
              <div class="item-col"></div>
              {#each activePlayers as player, i (i)}
                <div class="player-col" class:me={i === myPlayerIndex}>
                  {player.name.substring(0, 4)}
                </div>
              {/each}
            </div>

            {#each rooms as room (room.id)}
              <div
                class="table-row"
                class:eliminated={isRowEliminated('rooms', room.id)}
              >
                <div class="item-col">
                  <span class="item-icon">{room.icon}</span>
                  {room.name}
                </div>
                {#each activePlayers as _, playerIdx (playerIdx)}
                  <button
                    class="mark-cell {getMarkClass(marks.rooms[room.id]?.[playerIdx])}"
                    onclick={(e) => openMenu(e, 'rooms', room.id, playerIdx)}
                  >
                    {marks.rooms[room.id]?.[playerIdx] || ''}
                  </button>
                {/each}
              </div>
            {/each}
          </div>
        </section>
      </div>

      <!-- Mark Selection Menu -->
      {#if activeMenu}
        <div
          class="mark-menu"
          class:above={activeMenu.above}
          style="left: {activeMenu.x}px; top: {activeMenu.y}px;"
        >
          <button class="menu-btn check" onclick={() => setMark('✓')}>
            <span class="menu-icon">✓</span>
            <span class="menu-label">Nála van</span>
          </button>
          <button class="menu-btn question" onclick={() => setMark('?')}>
            <span class="menu-icon">?</span>
            <span class="menu-label">Lehet nála</span>
          </button>
          <button class="menu-btn x" onclick={() => setMark('✗')}>
            <span class="menu-icon">✗</span>
            <span class="menu-label">Nincs nála</span>
          </button>
          <button class="menu-btn clear" onclick={() => setMark('')}>
            <span class="menu-icon">○</span>
            <span class="menu-label">Törlés</span>
          </button>
        </div>
        <!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
        <div class="menu-backdrop" onclick={closeMenu}></div>
      {/if}
    </div>
  {/if}
</main>

<style>
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Crimson+Pro:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap');

  :global(*) {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  :global(body) {
    background: #1a0f0a;
    min-height: 100vh;
    overflow-x: hidden;
  }

  .cluedo-app {
    --burgundy: #722F37;
    --burgundy-dark: #4a1f24;
    --burgundy-light: #8B3A44;
    --gold: #D4AF37;
    --gold-light: #E8C864;
    --gold-dark: #9A7B2B;
    --cream: #F5F0E1;
    --cream-dark: #E8E0C8;
    --parchment: #FFFAF0;
    --ink: #2C1810;
    --ink-light: #5C4030;

    font-family: 'Crimson Pro', Georgia, serif;
    min-height: 100vh;
    background: linear-gradient(135deg, #2C1810 0%, #1a0f0a 50%, #2C1810 100%);
    position: relative;
    color: var(--cream);
  }

  .paper-texture {
    position: fixed;
    inset: 0;
    background-image:
      url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
    opacity: 0.03;
    pointer-events: none;
    z-index: 0;
  }

  /* SETUP SCREEN */
  .setup-screen {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 2rem 1rem;
    position: relative;
    z-index: 1;
  }

  .title-header {
    text-align: center;
    margin-bottom: 2rem;
    position: relative;
  }

  .title-header h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(3rem, 12vw, 5rem);
    font-weight: 700;
    letter-spacing: 0.3em;
    color: var(--gold);
    text-shadow:
      0 2px 4px rgba(0,0,0,0.5),
      0 0 40px rgba(212, 175, 55, 0.3);
    margin-bottom: 0.5rem;
  }

  .subtitle {
    font-family: 'Crimson Pro', serif;
    font-size: 1.2rem;
    color: var(--cream);
    opacity: 0.8;
    font-style: italic;
    letter-spacing: 0.2em;
  }

  .ornament {
    position: absolute;
    top: 50%;
    width: 60px;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
  }
  .ornament.left { right: 100%; margin-right: 1rem; }
  .ornament.right { left: 100%; margin-left: 1rem; }

  .setup-card {
    background: linear-gradient(145deg, var(--burgundy-dark) 0%, var(--burgundy) 100%);
    border: 2px solid var(--gold-dark);
    border-radius: 12px;
    padding: 2rem;
    width: 100%;
    max-width: 420px;
    box-shadow:
      0 10px 40px rgba(0,0,0,0.5),
      inset 0 1px 0 rgba(255,255,255,0.1);
  }

  .setup-card h2 {
    font-family: 'Playfair Display', serif;
    color: var(--gold);
    font-size: 1.5rem;
    text-align: center;
    margin-bottom: 0.5rem;
  }

  .hint {
    text-align: center;
    font-size: 0.9rem;
    color: var(--cream);
    opacity: 0.7;
    margin-bottom: 1.5rem;
  }

  .players-grid {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    margin-bottom: 1.5rem;
  }

  .player-input-row {
    display: flex;
    gap: 0.5rem;
    align-items: center;
    transition: opacity 0.3s;
  }

  .player-input-row.inactive {
    opacity: 0.4;
  }

  .toggle-btn {
    width: 36px;
    height: 36px;
    border-radius: 50%;
    border: 2px solid var(--gold-dark);
    background: transparent;
    color: var(--cream);
    font-family: 'Playfair Display', serif;
    font-weight: 600;
    font-size: 1rem;
    cursor: pointer;
    transition: all 0.2s;
  }

  .toggle-btn.active {
    background: var(--gold);
    color: var(--ink);
    border-color: var(--gold);
  }

  .toggle-btn:disabled {
    cursor: default;
  }

  .player-input-row input {
    flex: 1;
    padding: 0.75rem 1rem;
    border: 1px solid var(--gold-dark);
    border-radius: 6px;
    background: rgba(0,0,0,0.3);
    color: var(--cream);
    font-family: 'Crimson Pro', serif;
    font-size: 1rem;
  }

  .player-input-row input::placeholder {
    color: rgba(245, 240, 225, 0.4);
  }

  .player-input-row input:focus {
    outline: none;
    border-color: var(--gold);
    box-shadow: 0 0 0 2px rgba(212, 175, 55, 0.2);
  }

  .player-input-row input:disabled {
    background: rgba(0,0,0,0.1);
    border-color: rgba(154, 123, 43, 0.3);
  }

  .me-btn {
    width: 36px;
    height: 36px;
    border-radius: 6px;
    border: 1px solid var(--gold-dark);
    background: transparent;
    font-size: 1.2rem;
    cursor: pointer;
    transition: all 0.2s;
    opacity: 0.5;
  }

  .me-btn.selected {
    background: var(--gold);
    border-color: var(--gold);
    opacity: 1;
    box-shadow: 0 0 10px rgba(212, 175, 55, 0.5);
  }

  .me-btn:disabled {
    opacity: 0.2;
    cursor: default;
  }

  .legend-box {
    background: rgba(0,0,0,0.2);
    border-radius: 8px;
    padding: 1rem;
    margin-bottom: 1.5rem;
  }

  .legend-box h3 {
    font-family: 'Playfair Display', serif;
    font-size: 1rem;
    color: var(--gold);
    margin-bottom: 0.75rem;
    text-align: center;
  }

  .legend-items {
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;
    gap: 0.5rem;
  }

  .legend-items > span {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    font-size: 0.9rem;
  }

  .mark {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 24px;
    height: 24px;
    border-radius: 4px;
    font-family: 'JetBrains Mono', monospace;
    font-weight: 600;
  }

  .mark-check {
    background: #2E7D32;
    color: white;
  }

  .mark-question {
    background: #F9A825;
    color: var(--ink);
  }

  .mark-x {
    background: #C62828;
    color: white;
  }

  .start-btn {
    width: 100%;
    padding: 1rem;
    background: linear-gradient(145deg, var(--gold) 0%, var(--gold-dark) 100%);
    border: none;
    border-radius: 8px;
    color: var(--ink);
    font-family: 'Playfair Display', serif;
    font-size: 1.2rem;
    font-weight: 600;
    letter-spacing: 0.1em;
    cursor: pointer;
    transition: all 0.3s;
    box-shadow: 0 4px 15px rgba(212, 175, 55, 0.3);
  }

  .start-btn:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(212, 175, 55, 0.4);
  }

  .start-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .magnifying-glass {
    position: fixed;
    bottom: 2rem;
    right: 2rem;
    width: 80px;
    height: 80px;
    opacity: 0.1;
    background:
      radial-gradient(circle at 35% 35%, transparent 30%, var(--gold) 32%, var(--gold) 38%, transparent 40%),
      linear-gradient(135deg, transparent 60%, var(--gold) 62%, var(--gold) 68%, transparent 70%);
    pointer-events: none;
  }

  /* GAME SCREEN */
  .game-screen {
    min-height: 100vh;
    padding: 0.5rem;
    position: relative;
    z-index: 1;
  }

  .game-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0.75rem;
    background: linear-gradient(90deg, var(--burgundy-dark), var(--burgundy), var(--burgundy-dark));
    border-bottom: 2px solid var(--gold-dark);
    margin-bottom: 0.5rem;
    border-radius: 8px;
  }

  .game-header h1 {
    font-family: 'Playfair Display', serif;
    font-size: 1.5rem;
    color: var(--gold);
    letter-spacing: 0.2em;
  }

  .back-btn {
    padding: 0.5rem 1rem;
    background: transparent;
    border: 1px solid var(--gold-dark);
    border-radius: 6px;
    color: var(--cream);
    font-family: 'Crimson Pro', serif;
    font-size: 0.9rem;
    cursor: pointer;
    transition: all 0.2s;
  }

  .back-btn:hover {
    background: var(--gold);
    color: var(--ink);
  }

  .player-badge {
    background: rgba(212, 175, 55, 0.2);
    padding: 0.4rem 0.8rem;
    border-radius: 20px;
    font-size: 0.85rem;
    color: var(--gold-light);
  }

  .tracking-container {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .tracking-block {
    background: linear-gradient(145deg, rgba(114, 47, 55, 0.8), rgba(74, 31, 36, 0.9));
    border: 1px solid var(--gold-dark);
    border-radius: 10px;
    padding: 0.75rem;
    box-shadow: 0 4px 20px rgba(0,0,0,0.3);
  }

  .block-title {
    font-family: 'Playfair Display', serif;
    font-size: 1.25rem;
    color: var(--gold);
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 0.75rem;
    padding-bottom: 0.5rem;
    border-bottom: 1px solid rgba(212, 175, 55, 0.3);
  }

  .block-title .icon {
    font-size: 1.2rem;
  }

  .tracking-table {
    display: flex;
    flex-direction: column;
    gap: 2px;
  }

  .table-header {
    display: flex;
    gap: 2px;
    padding-bottom: 0.5rem;
    border-bottom: 1px dashed rgba(212, 175, 55, 0.3);
    margin-bottom: 0.25rem;
  }

  .table-header .item-col {
    flex: 1;
    min-width: 100px;
  }

  .table-header .player-col {
    width: 44px;
    text-align: center;
    font-size: 0.7rem;
    color: var(--cream);
    opacity: 0.8;
    font-family: 'JetBrains Mono', monospace;
    text-transform: uppercase;
    letter-spacing: -0.02em;
  }

  .table-header .player-col.me {
    color: var(--gold);
    font-weight: 600;
    opacity: 1;
  }

  .table-row {
    display: flex;
    align-items: center;
    gap: 2px;
    padding: 0.35rem 0;
    border-radius: 4px;
    transition: all 0.2s;
  }

  .table-row:hover {
    background: rgba(212, 175, 55, 0.1);
  }

  .table-row.eliminated {
    opacity: 0.4;
    background: rgba(0,0,0,0.2);
  }

  .table-row.eliminated .item-col {
    text-decoration: line-through;
  }

  .table-row .item-col {
    flex: 1;
    min-width: 100px;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    font-size: 0.95rem;
    color: var(--cream);
  }

  .suspect-dot {
    width: 14px;
    height: 14px;
    border-radius: 50%;
    flex-shrink: 0;
  }

  .item-icon {
    font-size: 1rem;
    width: 20px;
    text-align: center;
  }

  .mark-cell {
    width: 44px;
    height: 36px;
    border: 1px solid rgba(212, 175, 55, 0.3);
    border-radius: 4px;
    background: rgba(0,0,0,0.2);
    color: var(--cream);
    font-family: 'JetBrains Mono', monospace;
    font-size: 1.1rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.15s;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .mark-cell:hover {
    border-color: var(--gold);
    background: rgba(212, 175, 55, 0.15);
  }

  .mark-cell:active {
    transform: scale(0.95);
  }

  .mark-cell.mark-check {
    background: #2E7D32;
    border-color: #4CAF50;
    color: white;
  }

  .mark-cell.mark-question {
    background: #F9A825;
    border-color: #FBC02D;
    color: var(--ink);
  }

  .mark-cell.mark-x {
    background: #C62828;
    border-color: #E53935;
    color: white;
  }

  /* Responsive */
  @media (min-width: 640px) {
    .game-screen {
      padding: 1rem;
    }

    .tracking-container {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 1rem;
    }

    .rooms-block {
      grid-column: span 2;
    }

    .mark-cell {
      width: 48px;
      height: 40px;
    }

    .table-header .player-col {
      width: 48px;
      font-size: 0.75rem;
    }
  }

  @media (min-width: 900px) {
    .tracking-container {
      grid-template-columns: repeat(3, 1fr);
    }

    .rooms-block {
      grid-column: span 1;
    }
  }

  /* Mark Selection Menu */
  .menu-backdrop {
    position: fixed;
    inset: 0;
    z-index: 99;
  }

  .mark-menu {
    position: fixed;
    transform: translateX(-50%);
    z-index: 100;
    background: linear-gradient(145deg, #3d2027, #2a1519);
    border: 2px solid var(--gold);
    border-radius: 12px;
    padding: 0.5rem;
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
    box-shadow:
      0 10px 40px rgba(0,0,0,0.6),
      0 0 20px rgba(212, 175, 55, 0.2);
    animation: menuAppear 0.15s ease-out;
    min-width: 140px;
  }

  .mark-menu.above {
    transform: translateX(-50%) translateY(-100%);
    animation: menuAppearAbove 0.15s ease-out;
  }

  @keyframes menuAppear {
    from {
      opacity: 0;
      transform: translateX(-50%) translateY(-8px) scale(0.95);
    }
    to {
      opacity: 1;
      transform: translateX(-50%) translateY(0) scale(1);
    }
  }

  @keyframes menuAppearAbove {
    from {
      opacity: 0;
      transform: translateX(-50%) translateY(-92%) scale(0.95);
    }
    to {
      opacity: 1;
      transform: translateX(-50%) translateY(-100%) scale(1);
    }
  }

  .menu-btn {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    padding: 0.6rem 0.75rem;
    border: none;
    border-radius: 8px;
    background: transparent;
    color: var(--cream);
    font-family: 'Crimson Pro', serif;
    font-size: 0.95rem;
    cursor: pointer;
    transition: all 0.15s;
    text-align: left;
  }

  .menu-btn:hover {
    background: rgba(255,255,255,0.1);
  }

  .menu-btn:active {
    transform: scale(0.98);
  }

  .menu-icon {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 28px;
    height: 28px;
    border-radius: 6px;
    font-family: 'JetBrains Mono', monospace;
    font-weight: 700;
    font-size: 1rem;
  }

  .menu-btn.check .menu-icon {
    background: #2E7D32;
    color: white;
  }

  .menu-btn.check:hover {
    background: rgba(46, 125, 50, 0.3);
  }

  .menu-btn.question .menu-icon {
    background: #F9A825;
    color: var(--ink);
  }

  .menu-btn.question:hover {
    background: rgba(249, 168, 37, 0.3);
  }

  .menu-btn.x .menu-icon {
    background: #C62828;
    color: white;
  }

  .menu-btn.x:hover {
    background: rgba(198, 40, 40, 0.3);
  }

  .menu-btn.clear .menu-icon {
    background: rgba(255,255,255,0.15);
    color: var(--cream);
    border: 1px dashed rgba(255,255,255,0.3);
  }

  .menu-btn.clear:hover {
    background: rgba(255,255,255,0.1);
  }

  .menu-label {
    flex: 1;
  }
</style>
