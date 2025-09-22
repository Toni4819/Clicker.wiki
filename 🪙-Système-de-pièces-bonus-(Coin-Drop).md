<head></head><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Parfait Antoine — voici une version<span class="Apple-converted-space"> </span><strong>corrigée, complète et fonctionnelle</strong><span class="Apple-converted-space"> </span>de ton système de drop de pièce, avec un<span class="Apple-converted-space"> </span><strong>wiki simple pour les joueurs</strong><span class="Apple-converted-space"> </span>à la fin. Le code est optimisé pour que la pièce apparaisse à un<span class="Apple-converted-space"> </span><strong>intervalle aléatoire entre 2 et 5 minutes</strong>, avec une chance de drop, un effet rare, et un feedback visuel.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🧩 Code complet :<span class="Apple-converted-space"> </span><code>initCoinDrop</code></h2><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-js">export function initCoinDrop({ els, state, save, renderMain }) {
  const DROP_CHANCE = 0.5       // 50% de chance de drop à chaque intervalle
  const RARE_CHANCE = 0.01      // 1% de chance que la pièce soit rare

  // S’assure que passiveClicksPerSecond est bien un nombre
  state.passiveClicksPerSecond = Number(state.passiveClicksPerSecond) || 0

  // Conteneur des messages en bas de l’écran
  const msgContainer = document.createElement('div')
  Object.assign(msgContainer.style, {
    position:       'fixed',
    bottom:         '20px',
    left:           '50%',
    transform:      'translateX(-50%)',
    display:        'flex',
    flexDirection:  'column',
    alignItems:     'center',
    gap:            '8px',
    zIndex:         '1001'
  })
  document.body.appendChild(msgContainer)

  // Affiche un message temporaire
  function showMessage(text) {
    const msg = document.createElement('div')
    Object.assign(msg.style, {
      backgroundColor: '#2196F3',
      color:           '#fff',
      padding:         '8px 12px',
      borderRadius:    '4px',
      boxShadow:       '0 2px 6px rgba(0,0,0,0.2)',
      fontSize:        '14px',
      opacity:         '0',
      transform:       'translateY(10px)',
      transition:      'opacity 0.3s, transform 0.3s'
    })
    msg.textContent = text
    msgContainer.appendChild(msg)

    requestAnimationFrame(() =&gt; {
      msg.style.opacity   = '1'
      msg.style.transform = 'translateY(0)'
    })

    setTimeout(() =&gt; {
      msg.style.opacity   = '0'
      msg.style.transform = 'translateY(10px)'
      setTimeout(() =&gt; msg.remove(), 300)
    }, 3000)
  }

  // Génère une pièce aléatoire
  function spawnCoin() {
    if (Math.random() &gt; DROP_CHANCE) return

    const coin = document.createElement('div')
    coin.className = 'coin-drop'
    coin.textContent = '🪙'
    Object.assign(coin.style, {
      position:   'fixed',
      zIndex:     '1000',
      fontSize:   '32px',
      cursor:     'pointer',
      transition: 'transform 0.2s',
      top:        `${Math.random() * 80 + 10}%`,
      left:       `${Math.random() * 80 + 10}%`
    })
    document.body.appendChild(coin)

    coin.addEventListener('click', event =&gt; {
      const isRare     = Math.random() &lt; RARE_CHANCE
      const multiplier = isRare ? 100 : Math.floor(Math.random() * 10) + 1
      const passive    = Number(state.passiveClicksPerSecond) || 0
      const gain       = passive * multiplier

      state.points += gain
      save()
      renderMain()

      const target = event.currentTarget
      target.textContent = isRare ? '💎 +100×!' : `💰 ×${multiplier}`
      target.style.transform = 'scale(1.5)'

      showMessage(`+${gain} pts ${isRare ? '(rare)' : ''}`)

      setTimeout(() =&gt; target.remove(), 800)
    })

    // Supprime la pièce après 30 secondes si non cliquée
    setTimeout(() =&gt; {
      if (coin.parentNode) coin.remove()
    }, 30_000)
  }

  // Boucle de drop avec intervalle aléatoire entre 2 et 5 minutes
  function startCoinLoop() {
    const randomDelay = Math.random() * (5 - 2) * 60 * 1000 + 2 * 60 * 1000
    setTimeout(() =&gt; {
      spawnCoin()
      startCoinLoop()
    }, randomDelay)
  }

  startCoinLoop()
}
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">📘 Wiki simple pour les joueurs</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🎯 Objectif</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Des pièces apparaissent aléatoirement sur l’écran. Cliquez dessus pour gagner des points bonus !</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🪙 Fonctionnement</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Une pièce peut apparaître<span class="Apple-converted-space"> </span><strong>toutes les 2 à 5 minutes</strong>.</li><li>Elle reste visible<span class="Apple-converted-space"> </span><strong>30 secondes</strong>.</li><li>Cliquez dessus pour gagner des points basés sur votre<span class="Apple-converted-space"> </span><strong>production passive</strong>.</li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">💰 Types de pièces</h3>
Type | Apparence | Multiplicateur | Message
-- | -- | -- | --
Normale | 🪙 | ×1 à ×10 | 💰 ×N
Rare | 💎 | ×100 | 💎 +100×!

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">📈 Astuce</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Plus votre<span class="Apple-converted-space"> </span><strong>passiveClicksPerSecond</strong><span class="Apple-converted-space"> </span>est élevé, plus les pièces rapportent de points !</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Tu veux que je t’aide à styliser la pièce avec une animation ou à ajouter un son au clic ? Je peux aussi t’écrire le README bilingue pour MCModels si tu veux le packer comme un module.</p>