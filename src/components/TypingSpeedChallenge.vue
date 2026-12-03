<script setup>
import { computed, nextTick, onUnmounted, ref } from 'vue'

const wordBank = 'curiosity turns small ideas into thoughtful work every new project teaches us something useful about people design and the details that make digital experiences feel clear calm and human good interfaces invite exploration while careful motion helps each moment find its rhythm build with patience test what matters and keep learning one useful step at a time'.split(' ')
const passage = ref(makePassage())
const duration = ref(30)
const typed = ref('')
const ready = ref(false)
const started = ref(false)
const finished = ref(false)
const elapsedSeconds = ref(0)
const startedAt = ref(0)
const input = ref(null)
let timerId

const correctCharacters = computed(() => {
  let total = 0
  for (let index = 0; index < typed.value.length; index += 1) {
    if (typed.value[index] === passage.value[index]) total += 1
  }
  return total
})
const accuracy = computed(() => typed.value.length ? Math.round((correctCharacters.value / typed.value.length) * 100) : 0)
const wordsPerMinute = computed(() => {
  if (!started.value) return 0
  const minutes = Math.max(elapsedSeconds.value, 0.1) / 60
  return Math.round((correctCharacters.value / 5) / minutes)
})
const timeLeft = computed(() => Math.max(0, duration.value - Math.floor(elapsedSeconds.value)))
const typedWords = computed(() => typed.value.trim() ? typed.value.trim().split(/\s+/).length : 0)
const status = computed(() => {
  if (finished.value) return 'Challenge complete — nice work.'
  if (started.value) return 'Keep going. Stay in rhythm.'
  if (ready.value) return 'Type the words below to start the clock.'
  return 'Choose a time and start when you’re ready.'
})

function makePassage() {
  const words = Array.from({ length: 110 }, () => wordBank[Math.floor(Math.random() * wordBank.length)])
  return `${words.join(' ')}.`
}

function setDuration(seconds) {
  if (started.value && !finished.value) return
  duration.value = seconds
  resetChallenge(false)
}

function resetChallenge(createNewPassage = true) {
  window.clearInterval(timerId)
  timerId = undefined
  typed.value = ''
  started.value = false
  finished.value = false
  elapsedSeconds.value = 0
  startedAt.value = 0
  ready.value = false
  if (createNewPassage) passage.value = makePassage()
}

async function startOrFocus() {
  if (!ready.value || finished.value) {
    resetChallenge()
    ready.value = true
  }
  await nextTick()
  input.value?.focus()
}

function onTyping(event) {
  typed.value = event.target.value.slice(0, passage.value.length)
  if (!started.value && typed.value.length) {
    started.value = true
    startedAt.value = Date.now()
    timerId = window.setInterval(updateClock, 100)
  }
  if (typed.value.length >= passage.value.length) finishChallenge()
}

function updateClock() {
  elapsedSeconds.value = Math.min((Date.now() - startedAt.value) / 1000, duration.value)
  if (elapsedSeconds.value >= duration.value) finishChallenge()
}

function finishChallenge() {
  if (finished.value) return
  if (startedAt.value) elapsedSeconds.value = Math.min((Date.now() - startedAt.value) / 1000, duration.value)
  finished.value = true
  window.clearInterval(timerId)
  timerId = undefined
}

function characterClass(index) {
  if (index < typed.value.length) return typed.value[index] === passage.value[index] ? 'typed-correct' : 'typed-error'
  if (index === typed.value.length && !finished.value) return 'typing-current'
  return ''
}

onUnmounted(() => window.clearInterval(timerId))
</script>

<template>
  <section id="arcade" class="typing-challenge section-pad">
    <div class="shell typing-layout">
      <div class="typing-intro">
        <p class="eyebrow"><span class="eyebrow-line"></span> A LITTLE BRAIN BREAK</p>
        <h2>Find your<br /><em>flow.</em></h2>
        <p class="typing-description">A quick typing challenge. Keep your pace, aim for accuracy, and see how many words you can get down before time runs out.</p>
        <div class="typing-how"><span class="typing-how-icon">⌁</span><span>Choose 30 or 60 seconds.<br /><strong>Your timer starts with your first keystroke.</strong></span></div>
      </div>

      <div class="typing-panel">
        <div class="typing-header">
          <div><span class="typing-label">KJ ARCADE / 01</span><h3>Typing speed challenge</h3></div>
          <div class="timer-display" :class="{ 'timer-urgent': ready && !finished && timeLeft <= 5 }"><strong>{{ String(timeLeft).padStart(2, '0') }}</strong><small>SECONDS</small></div>
        </div>

        <div class="typing-modes" aria-label="Challenge duration">
          <button v-for="seconds in [30, 60]" :key="seconds" type="button" :class="{ selected: duration === seconds }" :disabled="started && !finished" :aria-pressed="duration === seconds" @click="setDuration(seconds)">{{ seconds }} seconds</button>
          <span class="typing-live"><i></i> {{ started && !finished ? 'IN PROGRESS' : finished ? 'FINISHED' : 'READY' }}</span>
        </div>

        <div class="typing-stats" aria-label="Your results" aria-live="polite">
          <div><strong>{{ wordsPerMinute }}</strong><span>WORDS / MIN</span></div>
          <div><strong>{{ accuracy }}<small>%</small></strong><span>ACCURACY</span></div>
          <div><strong>{{ typedWords }}</strong><span>WORDS TYPED</span></div>
        </div>

        <p class="typing-status" aria-live="polite">{{ status }}</p>
        <div class="passage-wrap" :class="{ 'passage-disabled': !ready }" @click="ready && !finished && input?.focus()">
          <p class="sr-only">{{ passage }}</p>
          <div class="typing-passage" aria-hidden="true"><span v-for="(character, index) in passage" :key="index" :class="characterClass(index)">{{ character === ' ' ? '\u00a0' : character }}</span></div>
        </div>
        <label class="sr-only" for="typing-input">Type the displayed words here</label>
        <textarea id="typing-input" ref="input" :value="typed" class="typing-input" rows="2" :disabled="!ready || finished" autocomplete="off" autocapitalize="off" spellcheck="false" placeholder="Your typing goes here…" @input="onTyping"></textarea>

        <div class="typing-actions"><button class="typing-start" type="button" @click="startOrFocus">{{ finished ? 'Try again' : started ? 'Restart challenge' : ready ? 'Continue typing' : 'Start challenge' }} <span>{{ finished ? '↻' : '→' }}</span></button><span class="typing-hint">{{ finished ? 'Your result is above.' : 'Punctuation counts toward accuracy.' }}</span></div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.typing-challenge { padding-top: 32px; padding-bottom: clamp(72px, 8vw, 112px); background: var(--bg); }
.typing-layout { display: grid; grid-template-columns: .75fr 1.25fr; align-items: center; gap: clamp(36px, 6vw, 84px); }
.typing-intro h2 { margin: 0; color: var(--ink); font: 800 clamp(40px, 5.6vw, 76px)/.98 var(--display); letter-spacing: -.035em; }
.typing-intro h2 em { color: var(--accent); font: italic 400 1em Georgia, serif; letter-spacing: -.02em; }
.typing-description { max-width: 380px; margin: 18px 0 26px; color: var(--ink-soft); font-size: 14px; line-height: 1.8; }
.typing-how { display: flex; align-items: center; gap: 12px; color: var(--muted); font-size: 12px; line-height: 1.65; }
.typing-how strong { color: var(--ink); font-weight: 600; }
.typing-how-icon { display: grid; width: 38px; height: 38px; flex: 0 0 38px; place-items: center; border: 1px solid var(--border-strong); border-radius: 10px; color: var(--accent); background: var(--bg-elevated); font-size: 20px; }
.typing-panel { min-width: 0; padding: clamp(22px, 3vw, 30px); border: 1px solid var(--border); border-radius: 22px; background: var(--bg-glass); box-shadow: var(--glass-shadow); -webkit-backdrop-filter: blur(20px); backdrop-filter: blur(20px); }
.typing-header { display: flex; align-items: center; justify-content: space-between; gap: 15px; }
.typing-label { color: var(--accent); font: 500 10.5px var(--mono); letter-spacing: .12em; }
.typing-header h3 { margin: 6px 0 0; color: var(--ink); font: 700 clamp(19px, 2.2vw, 25px)/1.2 var(--display); letter-spacing: -.025em; }
.timer-display { display: flex; min-width: 74px; flex-direction: column; align-items: center; padding: 9px 12px; border: 1px solid var(--border); border-radius: 12px; background: var(--surface-charcoal); }
.timer-display strong { color: var(--ink); font: 700 24px/1 var(--display); font-variant-numeric: tabular-nums; }
.timer-display small { margin-top: 4px; color: var(--muted); font: 500 9px var(--mono); letter-spacing: .12em; }
.timer-display.timer-urgent { border-color: rgb(244 100 130 / 55%); box-shadow: 0 0 20px rgb(244 100 130 / 16%); }
.timer-urgent strong { color: #ff7a98; }
.typing-modes { display: flex; align-items: center; gap: 8px; margin-top: 20px; padding-bottom: 15px; border-bottom: 1px solid var(--border); }
.typing-modes button { padding: 8px 13px; border: 1px solid transparent; border-radius: 99px; color: var(--muted); background: transparent; font: 500 11px var(--mono); cursor: pointer; transition: background .2s, color .2s, border-color .2s; }
.typing-modes button.selected { border-color: var(--border-strong); color: var(--ink); background: var(--surface-charcoal); }
.typing-modes button:disabled { cursor: not-allowed; opacity: .55; }
.typing-live { display: inline-flex; align-items: center; gap: 7px; margin-left: auto; color: var(--muted); font: 500 10px var(--mono); letter-spacing: .08em; }
.typing-live i { width: 6px; height: 6px; border-radius: 50%; background: #65c97a; box-shadow: 0 0 8px #65c97a; }
.typing-stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin: 16px 0 14px; }
.typing-stats > div { display: grid; gap: 4px; padding: 12px 13px; border: 1px solid var(--border); border-radius: 12px; background: var(--surface-charcoal); }
.typing-stats strong { color: var(--ink); font: 700 22px/1 var(--display); font-variant-numeric: tabular-nums; }
.typing-stats strong small { margin-left: 2px; color: var(--accent); font-size: 13px; }
.typing-stats span { color: var(--muted); font: 500 9.5px var(--mono); letter-spacing: .08em; }
.typing-status { margin: 0 0 10px; color: var(--ink-soft); font-size: 12px; }
.passage-wrap { max-height: 150px; padding: 15px; overflow: auto; border: 1px solid var(--border); border-radius: 12px; background: var(--surface-charcoal); cursor: text; }
.passage-disabled { opacity: .78; }
.typing-passage { color: var(--muted); font: 13px/1.9 var(--mono); white-space: pre-wrap; overflow-wrap: anywhere; }
.typing-passage .typed-correct { color: var(--ink); font-weight: 500; }
.typing-passage .typed-error { border-radius: 2px; color: #ff9bb0; background: rgb(220 82 112 / 26%); }
html[data-theme='light'] .typing-passage .typed-error { color: #9b2443; background: rgb(220 82 112 / 18%); }
.typing-passage .typing-current { border-bottom: 2px solid var(--accent); color: var(--ink); animation: typing-caret 1s steps(2, start) infinite; }
.typing-input { display: block; width: 100%; min-height: 62px; margin-top: 12px; padding: 12px 14px; resize: vertical; border: 1px solid var(--border-strong); border-radius: 12px; outline: none; color: var(--ink); background: var(--surface-charcoal); font: 13px/1.6 var(--mono); transition: border-color .2s, box-shadow .2s; }
.typing-input::placeholder { color: var(--muted); opacity: .75; }
.typing-input:focus { border-color: var(--accent); box-shadow: 0 0 0 3px rgb(172 145 192 / 16%); }
.typing-input:disabled { opacity: .65; resize: none; }
.typing-actions { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-top: 16px; }
.typing-start { display: inline-flex; align-items: center; gap: 10px; padding: 11px 18px; border: 1px solid transparent; border-radius: 99px; color: var(--surface-bone-ink); background: var(--surface-bone); font: 600 12px var(--display); cursor: pointer; transition: transform .2s ease, opacity .2s ease; }
.typing-start span { font-size: 14px; }
.typing-start:hover { transform: translateY(-2px); opacity: .92; }
.typing-hint { color: var(--muted); font-size: 11px; text-align: right; }
.sr-only { position: absolute; width: 1px; height: 1px; padding: 0; overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; clip-path: inset(50%); }
@keyframes typing-caret { to { border-color: transparent; } }
@media (max-width: 900px) { .typing-challenge { padding-top: 12px; padding-bottom: 72px; }.typing-layout { grid-template-columns: 1fr; gap: 28px; }.typing-description { margin-bottom: 18px; } }
@media (max-width: 480px) { .typing-panel { padding: 18px 15px; border-radius: 18px; }.typing-stats { gap: 6px; }.typing-stats > div { padding: 10px 8px; }.typing-stats strong { font-size: 18px; }.typing-modes button { padding-inline: 10px; }.typing-actions { align-items: flex-start; flex-direction: column; }.typing-hint { text-align: left; } }
@media (prefers-reduced-motion: reduce) { .typing-passage .typing-current { animation: none; } }
</style>
