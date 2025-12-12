<script>
  import { onMount } from 'svelte';

  // Language state
  let lang = $state('hu');
  const LANG_KEY = 'cluedo-cuecard-lang';

  // Translations
  const translations = {
    hu: {
      // Title & Header
      title: 'CLUEDO',
      subtitle: 'Nyomozói Jegyzetfüzet',
      back: '← Vissza',
      newGame: 'Új Játék',

      // Categories
      who: 'Ki?',
      withWhat: 'Mivel?',
      where: 'Hol?',

      // Suspects
      suspects: {
        green: 'Green',
        mustard: 'Mustard',
        peacock: 'Peacock',
        plum: 'Plum',
        scarlett: 'Scarlett',
        white: 'White'
      },

      // Weapons
      weapons: {
        candlestick: 'Gyertyatartó',
        dagger: 'Tőr',
        leadpipe: 'Ólmosbot',
        revolver: 'Revolver',
        rope: 'Kötél',
        wrench: 'Csavarkulcs'
      },

      // Rooms
      rooms: {
        ballroom: 'Bálterem',
        billiard: 'Billiárdszoba',
        conservatory: 'Télkert',
        dining: 'Ebédlő',
        hall: 'Hall',
        kitchen: 'Konyha',
        library: 'Könyvtár',
        lounge: 'Társalgó',
        study: 'Dolgozószoba'
      },

      // Setup
      players: 'Játékosok',
      playersHint: 'Add meg a játékosok neveit (min. 2, max. 6)',
      playerPlaceholder: 'Játékos {n} neve...',
      iAmThis: 'Én vagyok',
      startGame: 'Nyomozás Indítása',
      rules: 'Játékszabályok',

      // Marks
      marks: 'Jelölések',
      hasIt: 'Nála van',
      mightHave: 'Lehet nála',
      doesntHave: 'Nincs nála',
      clear: 'Törlés',

      // Solution badges
      murderer: 'GYILKOS!',
      weapon: 'FEGYVER!',
      location: 'HELYSZÍN!',
      possible: 'Lehetséges',

      // New game dialog
      newGameTitle: 'Új Játék',
      newGameText: 'Válaszd ki hogyan szeretnél új játékot kezdeni:',
      samePlayers: 'Ugyanazokkal a játékosokkal',
      newPlayers: 'Új játékosokkal',
      cancel: 'Mégse',

      // Rules
      rulesTitle: 'Játékszabályok',
      rulesSections: {
        objective: 'A játék célja',
        objectiveText: 'Ki kell deríteni a gyilkosság három elemét:',
        objectiveWho: 'A gyilkos személye',
        objectiveWeapon: 'A gyilkosság fegyvere',
        objectiveWhere: 'A gyilkosság helyszíne',

        setup: 'Előkészületek',
        setupItems: [
          'A 6 játékfigurát helyezd a kijelölt kezdőhelyekre',
          'A 6 fegyvert oszd el a különböző szobákban',
          'Keverd meg külön a személyeket, fegyvereket és szobákat ábrázoló kártyákat',
          'Mindhárom pakliból húzz egy-egy kártyát és tedd a "Gyilkos borítékba" – senki se lássa!',
          'A maradék kártyákat oszd szét a játékosok között'
        ],

        movement: 'Mozgás',
        movementItems: [
          'Dobj a kockával és lépj a dobott értéknek megfelelően',
          'Csak egyenes vonalban léphetsz (előre, hátra, oldalra) – átlósan soha!',
          'Egy mezőn nem állhat két figura egyszerre',
          'Szobába az ajtón keresztül léphetsz be',
          'Titkos átjárók: Egyes szobák között titkos folyosók vannak – ezekkel dobás nélkül átléphetsz'
        ],

        suggestion: 'Tippelés',
        suggestionText: 'Ha egy szobában vagy, tippelhetsz:',
        suggestionItems: [
          'Nevezz meg egy személyt, egy fegyvert és az aktuális szobát',
          'A megnevezett figurát és fegyvert húzd át a szobába',
          'A tőled balra ülő játékos kezdi a cáfolást',
          'Ha van nála a tipp bármelyik kártyája, egy kártyát titokban megmutat neked',
          'Ha nincs nála, a következő játékos próbálkozik',
          'Jegyzeteld fel amit megtudtál!'
        ],

        accusation: 'Gyanúsítás',
        accusationText: 'Ha biztos vagy a megoldásban, a tippelés után gyanúsíthatsz:',
        accusationItems: [
          'Először tedd meg a tipped a szobában',
          'Ezután mondd ki a gyanúsítást: személy + fegyver + szoba (bármelyik szobát mondhatod!)',
          'Titokban nézd meg a "Gyilkos boríték" tartalmát',
          'Ha helyes: Megnyerted a játékot!',
          'Ha téves: Kiesel a játékból, de továbbra is cáfolnod kell a többiek tippjeit'
        ],
        accusationWarning: 'Csak egyszer gyanúsíthatsz – gondold meg alaposan!',

        tips: 'Jegyzetelési tippek',
        tipsItems: [
          'Biztosan nála van a kártya',
          'Lehet, hogy nála van',
          'Biztosan nincs nála',
          'Ha minden játékosnál ✗ van → az a megoldás része!'
        ]
      }
    },
    en: {
      // Title & Header
      title: 'CLUE',
      subtitle: 'Detective Notepad',
      back: '← Back',
      newGame: 'New Game',

      // Categories
      who: 'Who?',
      withWhat: 'With What?',
      where: 'Where?',

      // Suspects
      suspects: {
        green: 'Mr. Green',
        mustard: 'Col. Mustard',
        peacock: 'Mrs. Peacock',
        plum: 'Prof. Plum',
        scarlett: 'Miss Scarlet',
        white: 'Mrs. White'
      },

      // Weapons
      weapons: {
        candlestick: 'Candlestick',
        dagger: 'Knife',
        leadpipe: 'Lead Pipe',
        revolver: 'Revolver',
        rope: 'Rope',
        wrench: 'Wrench'
      },

      // Rooms
      rooms: {
        ballroom: 'Ballroom',
        billiard: 'Billiard Room',
        conservatory: 'Conservatory',
        dining: 'Dining Room',
        hall: 'Hall',
        kitchen: 'Kitchen',
        library: 'Library',
        lounge: 'Lounge',
        study: 'Study'
      },

      // Setup
      players: 'Players',
      playersHint: 'Enter player names (min. 2, max. 6)',
      playerPlaceholder: 'Player {n} name...',
      iAmThis: 'This is me',
      startGame: 'Start Investigation',
      rules: 'Game Rules',

      // Marks
      marks: 'Marks',
      hasIt: 'Has it',
      mightHave: 'Might have',
      doesntHave: "Doesn't have",
      clear: 'Clear',

      // Solution badges
      murderer: 'MURDERER!',
      weapon: 'WEAPON!',
      location: 'LOCATION!',
      possible: 'Possible',

      // New game dialog
      newGameTitle: 'New Game',
      newGameText: 'Choose how to start a new game:',
      samePlayers: 'Same players',
      newPlayers: 'New players',
      cancel: 'Cancel',

      // Rules
      rulesTitle: 'Game Rules',
      rulesSections: {
        objective: 'Objective',
        objectiveText: 'Discover three things about the murder:',
        objectiveWho: 'The murderer',
        objectiveWeapon: 'The murder weapon',
        objectiveWhere: 'The location',

        setup: 'Setup',
        setupItems: [
          'Place the 6 character tokens on their starting positions',
          'Distribute the 6 weapons across different rooms',
          'Shuffle the suspect, weapon, and room cards separately',
          'Place one card from each pile into the "Murder Envelope" – no peeking!',
          'Deal the remaining cards to all players'
        ],

        movement: 'Movement',
        movementItems: [
          'Roll the dice and move according to the result',
          'Move only in straight lines (forward, backward, sideways) – never diagonally!',
          'Two tokens cannot occupy the same space',
          'Enter rooms through doorways',
          'Secret Passages: Some rooms have secret passages – use them to move without rolling'
        ],

        suggestion: 'Suggestion',
        suggestionText: 'When in a room, you can make a suggestion:',
        suggestionItems: [
          'Name a suspect, weapon, and the current room',
          'Move the named suspect and weapon into the room',
          'The player to your left tries to disprove first',
          'If they have any matching card, they privately show you one',
          "If they can't disprove, the next player tries",
          'Take notes on what you learn!'
        ],

        accusation: 'Accusation',
        accusationText: 'When certain of the solution, after your suggestion you may accuse:',
        accusationItems: [
          'First make your suggestion in a room',
          'Then state your accusation: suspect + weapon + room (any room!)',
          'Secretly check the "Murder Envelope"',
          'If correct: You win the game!',
          "If wrong: You're out, but must still disprove others' suggestions"
        ],
        accusationWarning: 'You only get one accusation – choose wisely!',

        tips: 'Note-taking Tips',
        tipsItems: [
          'Definitely has the card',
          'Might have the card',
          'Definitely does not have it',
          'If all players have ✗ → that\'s part of the solution!'
        ]
      }
    }
  };

  // Get translation helper
  let t = $derived(translations[lang]);

  // Game data - base items (names come from translations)
  const suspectData = [
    { id: 'green', color: '#228B22' },
    { id: 'mustard', color: '#FFD700' },
    { id: 'peacock', color: '#4169E1' },
    { id: 'plum', color: '#8B008B' },
    { id: 'scarlett', color: '#DC143C' },
    { id: 'white', color: '#F5F5F5' }
  ];

  const weaponData = [
    { id: 'candlestick', icon: '🕯️' },
    { id: 'dagger', icon: '🗡️' },
    { id: 'leadpipe', icon: '🔧' },
    { id: 'revolver', icon: '🔫' },
    { id: 'rope', icon: '🪢' },
    { id: 'wrench', icon: '🔩' }
  ];

  const roomData = [
    { id: 'ballroom', icon: '💃' },
    { id: 'billiard', icon: '🎱' },
    { id: 'conservatory', icon: '🌿' },
    { id: 'dining', icon: '🍽️' },
    { id: 'hall', icon: '🚪' },
    { id: 'kitchen', icon: '🍳' },
    { id: 'library', icon: '📚' },
    { id: 'lounge', icon: '🛋️' },
    { id: 'study', icon: '📝' }
  ];

  // Derived translated items
  let suspects = $derived(suspectData.map(s => ({ ...s, name: t.suspects[s.id] })));
  let weapons = $derived(weaponData.map(w => ({ ...w, name: t.weapons[w.id] })));
  let rooms = $derived(roomData.map(r => ({ ...r, name: t.rooms[r.id] })));

  // localStorage key
  const STORAGE_KEY = 'cluedo-cuecard-state';

  // Toggle language
  function toggleLang() {
    lang = lang === 'hu' ? 'en' : 'hu';
    try {
      localStorage.setItem(LANG_KEY, lang);
    } catch (e) {
      console.warn('Could not save language:', e);
    }
  }

  // Load language from localStorage
  function loadLang() {
    try {
      const saved = localStorage.getItem(LANG_KEY);
      if (saved && (saved === 'hu' || saved === 'en')) {
        lang = saved;
      }
    } catch (e) {
      console.warn('Could not load language:', e);
    }
  }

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

  // New game dialog state
  let showNewGameDialog = $state(false);

  // Rules modal state
  let showRules = $state(false);

  // Load state from localStorage on mount
  onMount(() => {
    loadLang();
    loadState();
  });

  // Save state to localStorage
  function saveState() {
    const state = {
      gameStarted,
      players,
      myPlayerIndex,
      marks
    };
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    } catch (e) {
      console.warn('Could not save state:', e);
    }
  }

  // Load state from localStorage
  function loadState() {
    try {
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) {
        const state = JSON.parse(saved);
        gameStarted = state.gameStarted || false;
        players = state.players || [
          { name: '', active: true },
          { name: '', active: true },
          { name: '', active: false },
          { name: '', active: false },
          { name: '', active: false },
          { name: '', active: false }
        ];
        myPlayerIndex = state.myPlayerIndex || 0;
        marks = state.marks || { suspects: {}, weapons: {}, rooms: {} };
      }
    } catch (e) {
      console.warn('Could not load state:', e);
    }
  }

  // Auto-save when state changes
  $effect(() => {
    if (typeof window !== 'undefined') {
      saveState();
    }
  });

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

  // Open new game dialog
  function openNewGameDialog() {
    showNewGameDialog = true;
  }

  // Start new game with same players
  function newGameSamePlayers() {
    initializeMarks();
    showNewGameDialog = false;
  }

  // Start new game with new players
  function newGameNewPlayers() {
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
    showNewGameDialog = false;
  }

  // Close new game dialog
  function closeNewGameDialog() {
    showNewGameDialog = false;
  }

  // Open rules modal
  function openRules() {
    showRules = true;
  }

  // Close rules modal
  function closeRules() {
    showRules = false;
  }

  // Reset game (back to setup - keeps players)
  function resetGame() {
    gameStarted = false;
  }

  // Get row status: 'answer' if all X, 'possible' if 1-2 ? and rest X, 'eliminated' if has ✓
  function getRowStatus(category, itemId) {
    const row = marks[category]?.[itemId];
    if (!row || row.length === 0) return 'normal';

    const hasCheck = row.includes('✓');
    if (hasCheck) return 'eliminated';

    const xCount = row.filter(m => m === '✗').length;
    const qCount = row.filter(m => m === '?').length;
    const emptyCount = row.filter(m => m === '').length;

    // All X = definite answer (no one has it = it's the solution)
    if (xCount === row.length) return 'answer';

    // 1-2 question marks and rest are X = possible answer
    if (qCount >= 1 && qCount <= 2 && xCount === row.length - qCount && emptyCount === 0) {
      return 'possible';
    }

    return 'normal';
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

  // Check if row is eliminated (someone has ✓) - kept for backwards compatibility
  function isRowEliminated(category, itemId) {
    return getRowStatus(category, itemId) === 'eliminated';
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
        <button class="lang-btn" onclick={toggleLang} title="Switch language">
          {lang === 'hu' ? '🇬🇧' : '🇭🇺'}
        </button>
        <div class="ornament left"></div>
        <h1>{t.title}</h1>
        <p class="subtitle">{t.subtitle}</p>
        <div class="ornament right"></div>
      </header>

      <div class="setup-card">
        <h2>{t.players}</h2>
        <p class="hint">{t.playersHint}</p>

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
                placeholder={t.playerPlaceholder.replace('{n}', i + 1)}
                bind:value={player.name}
                disabled={!player.active}
                maxlength="12"
              />

              <button
                class="me-btn"
                class:selected={myPlayerIndex === i && player.active}
                onclick={() => { if (player.active) myPlayerIndex = i; }}
                disabled={!player.active}
                title={t.iAmThis}
              >
                👤
              </button>
            </div>
          {/each}
        </div>

        <div class="legend-box">
          <h3>{t.marks}</h3>
          <div class="legend-items">
            <span><span class="mark mark-check">✓</span> {t.hasIt}</span>
            <span><span class="mark mark-question">?</span> {t.mightHave}</span>
            <span><span class="mark mark-x">✗</span> {t.doesntHave}</span>
          </div>
        </div>

        <button
          class="start-btn"
          onclick={startGame}
          disabled={activePlayers.length < 2}
        >
          {t.startGame}
        </button>

        <button class="rules-btn" onclick={openRules}>
          📜 {t.rules}
        </button>
      </div>

      <div class="magnifying-glass"></div>
    </div>
  {:else}
    <!-- GAME SCREEN -->
    <div class="game-screen">
      <header class="game-header">
        <div class="header-left">
          <button class="back-btn" onclick={resetGame}>{t.back}</button>
          <button class="rules-btn-small" onclick={openRules}>📜</button>
          <button class="lang-btn-small" onclick={toggleLang}>
            {lang === 'hu' ? '🇬🇧' : '🇭🇺'}
          </button>
        </div>
        <h1>{t.title}</h1>
        <button class="new-game-btn" onclick={openNewGameDialog}>{t.newGame}</button>
      </header>

      <div class="tracking-container">
        <!-- KI? - SUSPECTS -->
        <section class="tracking-block suspects-block">
          <h2 class="block-title">
            <span class="icon">🎭</span>
            {t.who}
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
              {@const status = getRowStatus('suspects', suspect.id)}
              <div
                class="table-row"
                class:eliminated={status === 'eliminated'}
                class:answer={status === 'answer'}
                class:possible={status === 'possible'}
              >
                <div class="item-col">
                  <span
                    class="suspect-dot"
                    style="background-color: {suspect.color}; {suspect.id === 'white' ? 'border: 1px solid #333;' : ''}"
                  ></span>
                  {suspect.name}
                  {#if status === 'answer'}<span class="status-badge answer-badge">🎯 {t.murderer}</span>{/if}
                  {#if status === 'possible'}<span class="status-badge possible-badge">❓ {t.possible}</span>{/if}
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
            {t.withWhat}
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
              {@const status = getRowStatus('weapons', weapon.id)}
              <div
                class="table-row"
                class:eliminated={status === 'eliminated'}
                class:answer={status === 'answer'}
                class:possible={status === 'possible'}
              >
                <div class="item-col">
                  <span class="item-icon">{weapon.icon}</span>
                  {weapon.name}
                  {#if status === 'answer'}<span class="status-badge answer-badge">🎯 {t.weapon}</span>{/if}
                  {#if status === 'possible'}<span class="status-badge possible-badge">❓ {t.possible}</span>{/if}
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
            {t.where}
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
              {@const status = getRowStatus('rooms', room.id)}
              <div
                class="table-row"
                class:eliminated={status === 'eliminated'}
                class:answer={status === 'answer'}
                class:possible={status === 'possible'}
              >
                <div class="item-col">
                  <span class="item-icon">{room.icon}</span>
                  {room.name}
                  {#if status === 'answer'}<span class="status-badge answer-badge">🎯 {t.location}</span>{/if}
                  {#if status === 'possible'}<span class="status-badge possible-badge">❓ {t.possible}</span>{/if}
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
            <span class="menu-label">{t.hasIt}</span>
          </button>
          <button class="menu-btn question" onclick={() => setMark('?')}>
            <span class="menu-icon">?</span>
            <span class="menu-label">{t.mightHave}</span>
          </button>
          <button class="menu-btn x" onclick={() => setMark('✗')}>
            <span class="menu-icon">✗</span>
            <span class="menu-label">{t.doesntHave}</span>
          </button>
          <button class="menu-btn clear" onclick={() => setMark('')}>
            <span class="menu-icon">○</span>
            <span class="menu-label">{t.clear}</span>
          </button>
        </div>
        <!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
        <div class="menu-backdrop" onclick={closeMenu}></div>
      {/if}

      <!-- New Game Dialog -->
      {#if showNewGameDialog}
        <div class="dialog-container">
          <!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
          <div class="dialog-backdrop" onclick={closeNewGameDialog}></div>
          <div class="dialog">
            <h3>{t.newGameTitle}</h3>
            <p>{t.newGameText}</p>
            <div class="dialog-buttons">
              <button class="dialog-btn primary" onclick={newGameSamePlayers}>
                🔄 {t.samePlayers}
              </button>
              <button class="dialog-btn secondary" onclick={newGameNewPlayers}>
                👥 {t.newPlayers}
              </button>
              <button class="dialog-btn cancel" onclick={closeNewGameDialog}>
                {t.cancel}
              </button>
            </div>
          </div>
        </div>
      {/if}
    </div>
  {/if}

  <!-- Rules Modal -->
  {#if showRules}
    <div class="rules-container">
      <!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
      <div class="rules-backdrop" onclick={closeRules}></div>
      <div class="rules-modal">
        <div class="rules-header">
          <h2>📜 {t.rulesTitle}</h2>
          <button class="rules-close" onclick={closeRules}>✕</button>
        </div>
        <div class="rules-content">
          <section class="rules-section">
            <h3>🎯 {t.rulesSections.objective}</h3>
            <p>{t.rulesSections.objectiveText}</p>
            <ul>
              <li><strong>{t.who}</strong> – {t.rulesSections.objectiveWho}</li>
              <li><strong>{t.withWhat}</strong> – {t.rulesSections.objectiveWeapon}</li>
              <li><strong>{t.where}</strong> – {t.rulesSections.objectiveWhere}</li>
            </ul>
          </section>

          <section class="rules-section">
            <h3>🎲 {t.rulesSections.setup}</h3>
            <ul>
              {#each t.rulesSections.setupItems as item}
                <li>{item}</li>
              {/each}
            </ul>
          </section>

          <section class="rules-section">
            <h3>🚶 {t.rulesSections.movement}</h3>
            <ul>
              {#each t.rulesSections.movementItems as item}
                <li>{item}</li>
              {/each}
            </ul>
          </section>

          <section class="rules-section">
            <h3>🔍 {t.rulesSections.suggestion}</h3>
            <p>{t.rulesSections.suggestionText}</p>
            <ol>
              {#each t.rulesSections.suggestionItems as item}
                <li>{item}</li>
              {/each}
            </ol>
          </section>

          <section class="rules-section">
            <h3>⚖️ {t.rulesSections.accusation}</h3>
            <p>{t.rulesSections.accusationText}</p>
            <ol>
              {#each t.rulesSections.accusationItems as item}
                <li>{item}</li>
              {/each}
            </ol>
            <p class="warning">⚠️ {t.rulesSections.accusationWarning}</p>
          </section>

          <section class="rules-section">
            <h3>📝 {t.rulesSections.tips}</h3>
            <ul>
              <li><span class="mark-inline check">✓</span> – {t.rulesSections.tipsItems[0]}</li>
              <li><span class="mark-inline question">?</span> – {t.rulesSections.tipsItems[1]}</li>
              <li><span class="mark-inline x">✗</span> – {t.rulesSections.tipsItems[2]}</li>
              <li>{t.rulesSections.tipsItems[3]}</li>
            </ul>
          </section>
        </div>
      </div>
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

  /* New Game Button */
  .new-game-btn {
    padding: 0.5rem 1rem;
    background: linear-gradient(145deg, var(--gold), var(--gold-dark));
    border: none;
    border-radius: 6px;
    color: var(--ink);
    font-family: 'Crimson Pro', serif;
    font-size: 0.9rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
    box-shadow: 0 2px 8px rgba(212, 175, 55, 0.3);
  }

  .new-game-btn:hover {
    transform: translateY(-1px);
    box-shadow: 0 4px 12px rgba(212, 175, 55, 0.4);
  }

  .new-game-btn:active {
    transform: scale(0.98);
  }

  /* Solution Detection - Answer Row */
  .table-row.answer {
    background: linear-gradient(90deg, rgba(46, 125, 50, 0.3), rgba(46, 125, 50, 0.15)) !important;
    border: 1px solid #4CAF50;
    border-radius: 6px;
    opacity: 1 !important;
    animation: answerPulse 2s ease-in-out infinite;
  }

  .table-row.answer .item-col {
    text-decoration: none !important;
    color: #81C784;
    font-weight: 600;
  }

  @keyframes answerPulse {
    0%, 100% { box-shadow: 0 0 5px rgba(76, 175, 80, 0.3); }
    50% { box-shadow: 0 0 15px rgba(76, 175, 80, 0.5); }
  }

  /* Solution Detection - Possible Row */
  .table-row.possible {
    background: linear-gradient(90deg, rgba(249, 168, 37, 0.25), rgba(249, 168, 37, 0.1)) !important;
    border: 1px solid #FBC02D;
    border-radius: 6px;
    opacity: 1 !important;
  }

  .table-row.possible .item-col {
    text-decoration: none !important;
    color: #FFD54F;
  }

  /* Status Badges */
  .status-badge {
    font-size: 0.7rem;
    padding: 0.15rem 0.4rem;
    border-radius: 4px;
    margin-left: 0.5rem;
    white-space: nowrap;
    font-family: 'JetBrains Mono', monospace;
    font-weight: 600;
    letter-spacing: 0.02em;
  }

  .answer-badge {
    background: #2E7D32;
    color: white;
    animation: badgePulse 1.5s ease-in-out infinite;
  }

  @keyframes badgePulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.7; }
  }

  .possible-badge {
    background: #F57F17;
    color: white;
  }

  /* New Game Dialog */
  .dialog-container {
    position: fixed;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 200;
    padding: 1rem;
  }

  .dialog-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.7);
    backdrop-filter: blur(4px);
  }

  .dialog {
    position: relative;
    background: linear-gradient(145deg, var(--burgundy-dark) 0%, var(--burgundy) 100%);
    border: 2px solid var(--gold);
    border-radius: 12px;
    padding: 1.5rem;
    max-width: 320px;
    width: 100%;
    box-shadow:
      0 20px 60px rgba(0,0,0,0.6),
      0 0 30px rgba(212, 175, 55, 0.2);
    animation: dialogAppear 0.2s ease-out;
  }

  @keyframes dialogAppear {
    from {
      opacity: 0;
      transform: scale(0.95) translateY(-10px);
    }
    to {
      opacity: 1;
      transform: scale(1) translateY(0);
    }
  }

  .dialog h3 {
    font-family: 'Playfair Display', serif;
    font-size: 1.4rem;
    color: var(--gold);
    text-align: center;
    margin-bottom: 0.75rem;
  }

  .dialog p {
    text-align: center;
    font-size: 0.95rem;
    color: var(--cream);
    opacity: 0.9;
    margin-bottom: 1.25rem;
  }

  .dialog-buttons {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .dialog-btn {
    padding: 0.75rem 1rem;
    border: none;
    border-radius: 8px;
    font-family: 'Crimson Pro', serif;
    font-size: 1rem;
    cursor: pointer;
    transition: all 0.2s;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
  }

  .dialog-btn.primary {
    background: linear-gradient(145deg, var(--gold) 0%, var(--gold-dark) 100%);
    color: var(--ink);
    font-weight: 600;
    box-shadow: 0 2px 10px rgba(212, 175, 55, 0.3);
  }

  .dialog-btn.primary:hover {
    transform: translateY(-1px);
    box-shadow: 0 4px 15px rgba(212, 175, 55, 0.4);
  }

  .dialog-btn.secondary {
    background: rgba(212, 175, 55, 0.2);
    color: var(--gold-light);
    border: 1px solid var(--gold-dark);
  }

  .dialog-btn.secondary:hover {
    background: rgba(212, 175, 55, 0.3);
  }

  .dialog-btn.cancel {
    background: transparent;
    color: var(--cream);
    opacity: 0.7;
    margin-top: 0.25rem;
  }

  .dialog-btn.cancel:hover {
    opacity: 1;
    background: rgba(255, 255, 255, 0.1);
  }

  .dialog-btn:active {
    transform: scale(0.98);
  }

  /* Header Left Group */
  .header-left {
    display: flex;
    gap: 0.5rem;
    align-items: center;
  }

  /* Rules Button (Setup Screen) */
  .rules-btn {
    width: 100%;
    padding: 0.75rem;
    margin-top: 0.75rem;
    background: transparent;
    border: 1px solid var(--gold-dark);
    border-radius: 8px;
    color: var(--gold-light);
    font-family: 'Crimson Pro', serif;
    font-size: 1rem;
    cursor: pointer;
    transition: all 0.2s;
  }

  .rules-btn:hover {
    background: rgba(212, 175, 55, 0.15);
    border-color: var(--gold);
  }

  /* Rules Button Small (Game Screen) */
  .rules-btn-small {
    padding: 0.5rem 0.75rem;
    background: transparent;
    border: 1px solid var(--gold-dark);
    border-radius: 6px;
    font-size: 1rem;
    cursor: pointer;
    transition: all 0.2s;
  }

  .rules-btn-small:hover {
    background: rgba(212, 175, 55, 0.2);
    border-color: var(--gold);
  }

  /* Language Button (Setup Screen) */
  .lang-btn {
    position: absolute;
    top: 0;
    right: 0;
    padding: 0.5rem 0.75rem;
    background: rgba(212, 175, 55, 0.2);
    border: 1px solid var(--gold-dark);
    border-radius: 6px;
    font-size: 1.2rem;
    cursor: pointer;
    transition: all 0.2s;
  }

  .lang-btn:hover {
    background: rgba(212, 175, 55, 0.3);
    border-color: var(--gold);
  }

  /* Language Button Small (Game Screen) */
  .lang-btn-small {
    padding: 0.4rem 0.6rem;
    background: transparent;
    border: 1px solid var(--gold-dark);
    border-radius: 6px;
    font-size: 0.9rem;
    cursor: pointer;
    transition: all 0.2s;
  }

  .lang-btn-small:hover {
    background: rgba(212, 175, 55, 0.2);
    border-color: var(--gold);
  }

  /* Rules Modal */
  .rules-container {
    position: fixed;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 300;
    padding: 1rem;
  }

  .rules-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.8);
    backdrop-filter: blur(4px);
  }

  .rules-modal {
    position: relative;
    background: linear-gradient(145deg, var(--burgundy-dark) 0%, #2a1519 100%);
    border: 2px solid var(--gold);
    border-radius: 12px;
    max-width: 500px;
    width: 100%;
    max-height: 85vh;
    display: flex;
    flex-direction: column;
    box-shadow:
      0 20px 60px rgba(0,0,0,0.7),
      0 0 40px rgba(212, 175, 55, 0.15);
    animation: rulesAppear 0.25s ease-out;
  }

  @keyframes rulesAppear {
    from {
      opacity: 0;
      transform: scale(0.95) translateY(-20px);
    }
    to {
      opacity: 1;
      transform: scale(1) translateY(0);
    }
  }

  .rules-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1rem 1.25rem;
    border-bottom: 1px solid rgba(212, 175, 55, 0.3);
    flex-shrink: 0;
  }

  .rules-header h2 {
    font-family: 'Playfair Display', serif;
    font-size: 1.4rem;
    color: var(--gold);
    margin: 0;
  }

  .rules-close {
    width: 32px;
    height: 32px;
    border: none;
    border-radius: 6px;
    background: rgba(255, 255, 255, 0.1);
    color: var(--cream);
    font-size: 1.1rem;
    cursor: pointer;
    transition: all 0.2s;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .rules-close:hover {
    background: rgba(198, 40, 40, 0.5);
  }

  .rules-content {
    padding: 1rem 1.25rem;
    overflow-y: auto;
    flex: 1;
  }

  .rules-section {
    margin-bottom: 1.25rem;
  }

  .rules-section:last-child {
    margin-bottom: 0;
  }

  .rules-section h3 {
    font-family: 'Playfair Display', serif;
    font-size: 1.1rem;
    color: var(--gold);
    margin-bottom: 0.5rem;
    padding-bottom: 0.25rem;
    border-bottom: 1px dashed rgba(212, 175, 55, 0.3);
  }

  .rules-section p {
    font-size: 0.95rem;
    color: var(--cream);
    line-height: 1.5;
    margin-bottom: 0.5rem;
  }

  .rules-section ul,
  .rules-section ol {
    margin: 0;
    padding-left: 1.25rem;
    font-size: 0.9rem;
    color: var(--cream);
    line-height: 1.6;
  }

  .rules-section li {
    margin-bottom: 0.35rem;
  }

  .rules-section strong {
    color: var(--gold-light);
  }

  .rules-section .warning {
    background: rgba(198, 40, 40, 0.2);
    border: 1px solid rgba(198, 40, 40, 0.5);
    border-radius: 6px;
    padding: 0.5rem 0.75rem;
    font-size: 0.9rem;
    margin-top: 0.5rem;
  }

  /* Inline marks in rules */
  .mark-inline {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 20px;
    height: 20px;
    border-radius: 4px;
    font-family: 'JetBrains Mono', monospace;
    font-weight: 600;
    font-size: 0.8rem;
    vertical-align: middle;
    margin-right: 0.25rem;
  }

  .mark-inline.check {
    background: #2E7D32;
    color: white;
  }

  .mark-inline.question {
    background: #F9A825;
    color: var(--ink);
  }

  .mark-inline.x {
    background: #C62828;
    color: white;
  }

  /* Mobile adjustments for rules */
  @media (max-width: 480px) {
    .rules-modal {
      max-height: 90vh;
      margin: 0.5rem;
    }

    .rules-header {
      padding: 0.75rem 1rem;
    }

    .rules-content {
      padding: 0.75rem 1rem;
    }

    .rules-section h3 {
      font-size: 1rem;
    }

    .rules-section p,
    .rules-section ul,
    .rules-section ol {
      font-size: 0.85rem;
    }
  }
</style>
