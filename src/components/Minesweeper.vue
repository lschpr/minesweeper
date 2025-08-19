<template>
    <div class="ms">
      <!-- Top bar -->
      <header class="topbar">
        <div class="brand">🧩 Minesweeper</div>
  
        <div class="stats">
          <span>💣 <strong>{{ bombsLeft }}</strong></span>
          <span>⏱️ <strong>{{ time }}</strong></span>
        </div>
  
        <div class="controls">
          <select :value="difficultyKey" @change="onDifficultyChange($event)">
            <option v-for="(cfg, key) in DIFFICULTIES" :key="key" :value="key">
              {{ cfg.label }} ({{ cfg.cols }}×{{ cfg.rows }}, {{ cfg.mines }})
            </option>
          </select>
          <button @click="resetGame" class="face" :class="{ wow: mouseDown, dead: lost, win: won }">
            <span v-if="lost">💀</span>
            <span v-else-if="won">😎</span>
            <span v-else-if="mouseDown">😮</span>
            <span v-else>🙂</span>
          </button>
          <label class="flagmode">
            <input type="checkbox" v-model="flagMode" />
            Flag mode (mobile)
          </label>
        </div>
      </header>
  
      <!-- Board -->
      <div
        class="board"
        :style="boardStyle"
        ref="boardEl"
        tabindex="0"
        @keydown.stop.prevent="onKey"
        @mousedown="mouseDown = true"
        @mouseup="mouseDown = false"
        @mouseleave="mouseDown = false"
        @contextmenu.prevent
      >
        <div
          v-for="(cell, i) in flat"
          :key="i"
          class="cell"
          :class="cellClasses(cell, i)"
          @click="onCellLeft(i)"
          @contextmenu.prevent="onCellRight(i)"
          @dblclick="onCellChord(i)"
          @touchstart.passive="onCellTouch(i)"
        >
          <template v-if="cell.revealed">
            <template v-if="cell.mine">
              <span v-if="cell.exploded">💥</span>
              <span v-else>💣</span>
            </template>
            <template v-else>
              <span class="num" v-if="cell.adj > 0">{{ cell.adj }}</span>
            </template>
          </template>
          <template v-else>
            <span v-if="cell.flagged">🚩</span>
            <span v-else-if="cell.question">?</span>
            <span v-else>&nbsp;</span>
          </template>
        </div>
  
        <!-- overlays -->
        <div v-if="lost" class="overlay">
          <div class="overlay-card">
            <h2>Game Over</h2>
            <p>Time: <strong>{{ time }}</strong></p>
            <button @click="resetGame">Restart</button>
          </div>
        </div>
        <div v-if="won" class="overlay">
          <div class="overlay-card">
            <h2>You Win!</h2>
            <p>Time: <strong>{{ time }}</strong></p>
            <button @click="resetGame">Play again</button>
          </div>
        </div>
      </div>
  
      <!-- Help -->
      <footer class="help">
        <p>
          Click to reveal, right-click to flag (or toggle <em>Flag mode</em> on mobile).<br>
          Keyboard: ←/→/↑/↓ move cursor • <kbd>Space/Enter</kbd> reveal • <kbd>F</kbd> flag • <kbd>C</kbd> chord • <kbd>R</kbd> restart.
        </p>
      </footer>
    </div>
  </template>
  
  <script setup>
  import { ref, reactive, computed, onMounted, onUnmounted } from 'vue'
  
  /* ===== Config ===== */
  const DIFFICULTIES = {
    beginner:   { label: 'Beginner', rows: 9,  cols: 9,  mines: 10 },
    intermediate:{ label: 'Intermediate', rows: 16, cols: 16, mines: 40 },
    expert:     { label: 'Expert', rows: 16, cols: 30, mines: 99 },
  }
  const COLORS = {
    1:'#60a5fa', 2:'#34d399', 3:'#f87171', 4:'#a78bfa',
    5:'#fbbf24', 6:'#22d3ee', 7:'#f472b6', 8:'#9ca3af'
  }
  
  /* ===== Reactive state ===== */
  const difficultyKey = ref('beginner')
  const rows = ref(DIFFICULTIES[difficultyKey.value].rows)
  const cols = ref(DIFFICULTIES[difficultyKey.value].cols)
  const mines = ref(DIFFICULTIES[difficultyKey.value].mines)
  
  const board = ref(makeEmptyBoard(rows.value, cols.value))
  const firstClick = ref(true)
  const flags = ref(0)
  const revealedSafe = ref(0)
  const lost = ref(false)
  const won = ref(false)
  const mouseDown = ref(false)
  const flagMode = ref(false)
  
  /* Cursor for keyboard navigation */
  const cursor = reactive({ r: 0, c: 0 })
  
  /* Timer */
  const seconds = ref(0)
  let timerId = null
  const time = computed(() => new Date(seconds.value * 1000).toISOString().substring(14, 19))
  
  /* DOM ref */
  const boardEl = ref(null)
  
  /* ===== Helpers ===== */
  function makeEmptyBoard(r, c) {
    return Array.from({ length: r }, () =>
      Array.from({ length: c }, () => ({
        mine: false, revealed: false, flagged: false, question: false, adj: 0, exploded: false
      }))
    )
  }
  function inBounds(r, c) { return r>=0 && r<rows.value && c>=0 && c<cols.value }
  function eachNeighbor(r, c, cb) {
    for (let dr=-1; dr<=1; dr++) for (let dc=-1; dc<=1; dc++) {
      if (dr===0 && dc===0) continue
      const rr=r+dr, cc=c+dc
      if (inBounds(rr,cc)) cb(rr,cc)
    }
  }
  function computeAdjacents() {
    for (let r=0;r<rows.value;r++) for (let c=0;c<cols.value;c++) {
      let count=0
      eachNeighbor(r,c,(rr,cc)=>{ if (board.value[rr][cc].mine) count++ })
      board.value[r][c].adj = count
    }
  }
  function placeMines(safeSet) {
    let placed = 0
    while (placed < mines.value) {
      const r = Math.floor(Math.random()*rows.value)
      const c = Math.floor(Math.random()*cols.value)
      const key = `${r},${c}`
      if (safeSet.has(key) || board.value[r][c].mine) continue
      board.value[r][c].mine = true
      placed++
    }
    computeAdjacents()
  }
  function startTimer() {
    stopTimer()
    timerId = setInterval(()=> seconds.value += 1, 1000)
  }
  function stopTimer() {
    if (timerId) { clearInterval(timerId); timerId = null }
  }
  
  /* ===== Game flow ===== */
  function resetGame() {
    stopTimer()
    seconds.value = 0
    board.value = makeEmptyBoard(rows.value, cols.value)
    firstClick.value = true
    flags.value = 0
    revealedSafe.value = 0
    lost.value = false
    won.value = false
    cursor.r = 0; cursor.c = 0
    focusBoard()
  }
  function onDifficultyChange(e) {
    difficultyKey.value = e.target.value
    const cfg = DIFFICULTIES[difficultyKey.value]
    rows.value = cfg.rows; cols.value = cfg.cols; mines.value = cfg.mines
    resetGame()
  }
  function bombsLeftFn() {
  return mines.value - flags.value
    }
    const bombsLeftComputed = computed(bombsLeftFn)
  
  /* flatten for render */
  const flat = computed(()=> board.value.flat())
  
  /* Styling */
  const boardStyle = computed(() => {
    // Responsive cell sizing: aim for large cells but fit viewport
    const maxCellW = Math.floor(window.innerWidth  / cols.value)
    const maxCellH = Math.floor((window.innerHeight - 140) / rows.value) // subtract top/footer
    const size = Math.max(18, Math.min(36, Math.floor(Math.min(maxCellW, maxCellH))))
    return {
      '--cell': `${size}px`,
      gridTemplateColumns: `repeat(${cols.value}, var(--cell))`,
      gridTemplateRows:    `repeat(${rows.value}, var(--cell))`
    }
  })
  
  function cellClasses(cell, i) {
    const r = Math.floor(i / cols.value)
    const c = i % cols.value
    return {
      revealed: cell.revealed,
      mine: cell.mine && cell.revealed,
      flagged: cell.flagged,
      cursor: r === cursor.r && c === cursor.c && !lost.value && !won.value,
      [`n${cell.adj}`]: cell.revealed && !cell.mine && cell.adj > 0
    }
  }
  
  /* ===== Actions ===== */
  function safeFirstClickSet(r, c) {
    const s = new Set([`${r},${c}`])
    eachNeighbor(r,c,(rr,cc)=> s.add(`${rr},${cc}`))
    return s
  }
  function reveal(r, c) {
    if (!inBounds(r,c) || lost.value || won.value) return
    const cell = board.value[r][c]
    if (cell.revealed || cell.flagged) return
  
    if (firstClick.value) {
      placeMines(safeFirstClickSet(r,c)) // never die on first click
      firstClick.value = false
      startTimer()
    }
  
    cell.revealed = true
  
    if (cell.mine) {
      cell.exploded = true
      lose()
      return
    }
  
    revealedSafe.value++
    if (cell.adj === 0) floodReveal(r, c)
  
    checkWin()
  }
  function floodReveal(r, c) {
    const q = [[r,c]]
    const seen = new Set([`${r},${c}`])
    while (q.length) {
      const [rr,cc] = q.shift()
      eachNeighbor(rr,cc,(nr,nc)=>{
        const n = board.value[nr][nc]
        if (n.revealed || n.flagged || n.mine) return
        const key = `${nr},${nc}`
        if (seen.has(key)) return
        n.revealed = true
        revealedSafe.value++
        seen.add(key)
        if (n.adj === 0) q.push([nr,nc])
      })
    }
  }
  function flag(r, c) {
    if (!inBounds(r,c) || lost.value || won.value) return
    const cell = board.value[r][c]
    if (cell.revealed) return
    cell.flagged = !cell.flagged
    if (cell.flagged) { flags.value++ } else { flags.value-- }
  }
  function chord(r, c) {
    const cell = board.value[r][c]
    if (!cell.revealed || cell.adj === 0) return
    let flagCount = 0
    const hidden = []
    eachNeighbor(r,c,(rr,cc)=>{
      const n = board.value[rr][cc]
      if (n.flagged) flagCount++
      else if (!n.revealed) hidden.push([rr,cc])
    })
    if (flagCount === cell.adj) {
      // reveal all hidden
      for (const [rr,cc] of hidden) {
        const n = board.value[rr][cc]
        if (n.flagged) continue
        if (n.mine) { n.revealed = true; n.exploded = true; lose(); return }
        reveal(rr, cc)
      }
    }
  }
  function lose() {
    lost.value = true
    stopTimer()
    // reveal all mines
    for (let r=0;r<rows.value;r++) for (let c=0;c<cols.value;c++) {
      const cell = board.value[r][c]
      if (cell.mine) cell.revealed = true
    }
  }
  function checkWin() {
    const needed = rows.value * cols.value - mines.value
    if (revealedSafe.value >= needed) {
      won.value = true
      stopTimer()
      // auto-flag remaining mines (optional)
      for (let r=0;r<rows.value;r++) for (let c=0;c<cols.value;c++) {
        const cell = board.value[r][c]
        if (cell.mine && !cell.flagged) { cell.flagged = true; flags.value++ }
      }
    }
  }
  
  /* ===== UI Handlers ===== */
  function indexToRC(i){ return { r: Math.floor(i/cols.value), c: i % cols.value } }
  function onCellLeft(i) {
    const { r, c } = indexToRC(i)
    if (flagMode.value) { flag(r, c); return }
    if (board.value[r][c].revealed) { chord(r, c); return }
    reveal(r, c)
  }
  function onCellRight(i) {
    const { r, c } = indexToRC(i)
    flag(r, c)
  }
  function onCellChord(i) {
    const { r, c } = indexToRC(i)
    chord(r, c)
  }
  function onCellTouch(i) {
    // simple: tap reveals; double-tap quickly to flag if in flagMode
    const { r, c } = indexToRC(i)
    if (flagMode.value) flag(r, c)
    else reveal(r, c)
  }
  
  /* Keyboard */
  function onKey(e) {
    if (lost.value || won.value) {
      if (e.code === 'KeyR') resetGame()
      return
    }
    switch (e.code) {
      case 'ArrowLeft':  cursor.c = Math.max(0, cursor.c - 1); break
      case 'ArrowRight': cursor.c = Math.min(cols.value - 1, cursor.c + 1); break
      case 'ArrowUp':    cursor.r = Math.max(0, cursor.r - 1); break
      case 'ArrowDown':  cursor.r = Math.min(rows.value - 1, cursor.r + 1); break
      case 'Space':
      case 'Enter': {
        const cell = board.value[cursor.r][cursor.c]
        if (cell.revealed) chord(cursor.r, cursor.c)
        else reveal(cursor.r, cursor.c)
        break
      }
      case 'KeyF': flag(cursor.r, cursor.c); break
      case 'KeyC': chord(cursor.r, cursor.c); break
      case 'KeyR': resetGame(); break
    }
  }
  
  /* Focus board for keyboard */
  function focusBoard(){ boardEl.value?.focus() }
  
  /* Mount */
  onMounted(() => {
    resetGame()
    focusBoard()
    // keep focus when clicking outside then back
    window.addEventListener('resize', () => { /* recompute CSS vars via boardStyle */ })
  })
  onUnmounted(() => stopTimer())
  
  /* expose for template */
  const bombsLeft = bombsLeftComputed
  </script>
  
  <style scoped>
  .ms {
    display: grid;
    grid-template-rows: auto 1fr auto;
    gap: .75rem;
    width: min(96vw, 1200px);
    height: calc(100dvh - 2rem);
  }
  
  /* Top bar */
  .topbar {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    align-items: center;
    gap: .75rem;
    background: #0e172b;
    border: 1px solid #1c2742;
    border-radius: .75rem;
    padding: .5rem .75rem;
  }
  .brand { font-weight: 700; letter-spacing: .2px; opacity: .95; }
  .stats { justify-self: center; display: flex; gap: 1rem; }
  .controls { justify-self: end; display: flex; gap: .5rem; align-items: center; }
  select, button {
    background: #1b2a4a; color: #e5e7eb; border: 1px solid #27406e; border-radius: .5rem;
    padding: .4rem .6rem; cursor: pointer;
  }
  .face { width: 2.2rem; text-align: center; }
  .flagmode { display: flex; gap: .35rem; align-items: center; font-size: .9rem; opacity: .9; }
  
  /* Board */
  .board {
    position: relative;
    place-self: center;
    display: grid;
    background: #0a1020;
    border: 2px solid #1c2742;
    border-radius: .5rem;
    box-shadow: inset 0 0 0 1px #0b1630;
    outline: none;
    touch-action: manipulation;
    user-select: none;
  }
  
  .cell {
    width: var(--cell);
    height: var(--cell);
    display: grid;
    place-items: center;
    box-shadow: inset 0 0 0 1px rgba(255,255,255,.06);
    font-weight: 700;
    font-size: calc(var(--cell) * .55);
    line-height: 1;
    color: #e5e7eb;
    cursor: pointer;
  }
  .cell.revealed {
    background: #0f1a30;
    cursor: default;
  }
  .cell.flagged:not(.revealed) { background: #0d1629; }
  .cell.cursor { outline: 2px solid #10b981; outline-offset: -2px; }
  
  /* Numbers color */
  .cell.n1 { color: #60a5fa; }
  .cell.n2 { color: #34d399; }
  .cell.n3 { color: #f87171; }
  .cell.n4 { color: #a78bfa; }
  .cell.n5 { color: #fbbf24; }
  .cell.n6 { color: #22d3ee; }
  .cell.n7 { color: #f472b6; }
  .cell.n8 { color: #9ca3af; }
  
  /* Overlays */
  .overlay { position: absolute; inset: 0; background: rgba(5,10,25,.65); display: grid; place-items: center; }
  .overlay-card {
    background: #0e172b; border: 1px solid #243054; border-radius: .75rem; padding: 1rem 1.25rem; text-align: center;
  }
  .overlay-card h2 { margin: 0 0 .25rem; }
  .overlay-card button { margin-top: .5rem; }
  
  /* Footer */
  .help { text-align: center; opacity: .9; }
  .help kbd {
    background: #101a31; border: 1px solid #243054; border-radius: 4px;
    padding: 0 .35rem; font-size: .8rem;
  }
  </style>
  