<script setup>
import { computed, ref } from 'vue'

/** Quiz questions. "correct" is the index of the right option. */
const questions = [
  {
    q: 'What does RAM stand for?',
    options: ['Really Awesome Memory', 'Random Access Memory', 'Read And Modify', 'Rapid Array Module'],
    correct: 1,
    why: 'Random Access Memory: any address can be reached directly in the same time.',
  },
  {
    q: 'How many transistors does a classic SRAM cell use per bit?',
    options: ['1', '2', '4', '6'],
    correct: 3,
    why: 'Six: four for the two cross-coupled inverters, two as access doors.',
  },
  {
    q: 'What does a DRAM cell store its bit in?',
    options: ['A capacitor', 'A magnet', 'Two inverters', 'A tiny SSD'],
    correct: 0,
    why: 'A capacitor. Charged = 1, empty = 0. One transistor controls access.',
  },
  {
    q: 'Why does DRAM need to be refreshed?',
    options: [
      'To clear viruses',
      'Because the capacitors slowly leak their charge',
      'To make it run cooler',
      'It does not need refresh',
    ],
    correct: 1,
    why: 'Capacitors leak. Without refresh, 1s fade into 0s and data is lost.',
  },
  {
    q: 'Which one is faster?',
    options: ['SRAM', 'DRAM', 'They are exactly the same', 'Depends on the RGB'],
    correct: 0,
    why: 'SRAM. No capacitor to charge or sense, so it answers in about a nanosecond.',
  },
  {
    q: 'Where is SRAM mostly used?',
    options: ['RAM sticks', 'USB drives', 'CPU cache', 'Hard drives'],
    correct: 2,
    why: 'CPU cache (L1, L2, L3), where speed matters the most.',
  },
  {
    q: 'Why are RAM sticks made of DRAM and not SRAM?',
    options: [
      'DRAM is faster',
      'DRAM is cheaper and much denser',
      'SRAM loses data without power but DRAM does not',
      'DRAM looks cooler',
    ],
    correct: 1,
    why: '1 transistor + 1 capacitor is tiny and cheap, so you can have gigabytes of it.',
  },
  {
    q: 'What happens to data in SRAM and DRAM when the power goes off?',
    options: ['Only DRAM loses it', 'Only SRAM loses it', 'Both lose it', 'Both keep it'],
    correct: 2,
    why: 'Both are volatile. No power, no data.',
  },
]

/** Creates an empty attempt list for every question. */
function emptyAttempts() {
  return questions.map(() => [])
}

const current = ref(0)
// Per question: the option indices the user clicked, in order.
const attempts = ref(emptyAttempts())
const lastPick = ref(null)
const done = ref(false)

const question = computed(() => questions[current.value])
const tried = computed(() => attempts.value[current.value])

/** True when the question at index qi has been answered correctly. */
function isSolved(qi) {
  return attempts.value[qi].includes(questions[qi].correct)
}

/** True when the first pick on question qi was the right one. */
function isFirstTry(qi) {
  return attempts.value[qi][0] === questions[qi].correct
}

const solved = computed(() => isSolved(current.value))
const solvedCount = computed(() => questions.filter((_, qi) => isSolved(qi)).length)
const allSolved = computed(() => solvedCount.value === questions.length)
// Only first-try answers count, otherwise retrying would always give a full score.
const score = computed(() => questions.filter((_, qi) => isFirstTry(qi)).length)
const progress = computed(() => (solvedCount.value / questions.length) * 100)

/** Ranks the final score with a matching vibe. */
const rank = computed(() => {
  const ratio = score.value / questions.length
  if (ratio === 1) {
    return { title: 'Memory GOAT', text: 'Perfect score. You could teach this class.' }
  }
  if (ratio >= 0.75) {
    return { title: 'Cache Certified', text: 'Fast and accurate, just like SRAM.' }
  }
  if (ratio >= 0.5) {
    return { title: 'Needs a Refresh', text: 'Like DRAM, some bits leaked. Run it back.' }
  }
  return { title: 'Data Lost', text: 'Power cycled your brain? Revisit the pages and try again.' }
})

/** Records a pick. Ignored once solved or if that option was already tried. */
function choose(i) {
  if (solved.value || tried.value.includes(i)) {
    return
  }
  tried.value.push(i)
  lastPick.value = i
}

/** Jumps to the question at index qi, if it exists. */
function goTo(qi) {
  if (qi >= 0 && qi < questions.length) {
    current.value = qi
    lastPick.value = null
  }
}

function restart() {
  current.value = 0
  attempts.value = emptyAttempts()
  lastPick.value = null
  done.value = false
}

/** CSS classes for an option based on what the user tried so far. */
function optionClass(i) {
  if (solved.value && i === question.value.correct) {
    return 'right'
  }
  if (tried.value.includes(i)) {
    // Shake only on the fresh pick, not when revisiting the question.
    return i === lastPick.value ? 'wrong shake' : 'wrong'
  }
  return solved.value ? 'dim' : ''
}

/** CSS class for a question dot in the navigation. */
function dotClass(qi) {
  const classes = []
  if (qi === current.value) {
    classes.push('active')
  }
  if (isFirstTry(qi)) {
    classes.push('right')
  } else if (isSolved(qi)) {
    classes.push('retry')
  }
  return classes
}
</script>

<template>
  <section class="wrap page-hero">
    <span class="tag">Step 05</span>
    <h1>Quiz: prove it</h1>
    <p>Eight questions. No googling. We are watching (we are not).</p>
  </section>

  <section class="wrap section">
    <div v-if="!done" class="card quiz">
      <div class="bar"><div class="fill" :style="{ width: progress + '%' }"></div></div>
      <p class="muted mono">Question {{ current + 1 }} / {{ questions.length }} &middot; Score {{ score }}</p>
      <h2>{{ question.q }}</h2>
      <div class="options">
        <button
          v-for="(opt, i) in question.options"
          :key="opt"
          class="option"
          :class="optionClass(i)"
          @click="choose(i)"
        >
          <span class="letter mono">{{ 'ABCD'[i] }}</span>
          {{ opt }}
        </button>
      </div>
      <div v-if="tried.length > 0" class="feedback">
        <template v-if="solved">
          <b class="good">{{ isFirstTry(current) ? 'Correct!' : 'Got it.' }}</b>
          {{ question.why }}
        </template>
        <template v-else>
          <b class="bad">Not quite.</b>
          Pick another option.
        </template>
      </div>

      <div class="dots">
        <button
          v-for="(item, qi) in questions"
          :key="item.q"
          class="dot mono"
          :class="dotClass(qi)"
          :aria-label="`Question ${qi + 1}`"
          @click="goTo(qi)"
        >
          {{ qi + 1 }}
        </button>
      </div>
      <div class="btn-row nav">
        <button class="btn" :disabled="current === 0" @click="goTo(current - 1)">&larr; Back</button>
        <button v-if="current + 1 < questions.length" class="btn primary" @click="goTo(current + 1)">
          Next &rarr;
        </button>
        <button v-else class="btn primary" :disabled="!allSolved" @click="done = true">See results</button>
      </div>
      <p v-if="current + 1 === questions.length && !allSolved" class="muted hint">
        Answer every question to see your results.
      </p>
    </div>

    <div v-else class="card result">
      <span class="tag">Your rank</span>
      <h1>{{ rank.title }}</h1>
      <p class="score mono">{{ score }} / {{ questions.length }}</p>
      <p>{{ rank.text }}</p>
      <div class="btn-row center">
        <button class="btn primary" @click="restart">Try again</button>
        <a href="#/" class="btn">Back to start</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.quiz {
  max-width: 720px;
  margin: 0 auto;
}

.bar {
  height: 10px;
  border: 2px solid var(--line);
  border-radius: 999px;
  overflow: hidden;
  margin-bottom: 12px;
}

.fill {
  height: 100%;
  background: var(--yellow);
  transition: width 0.3s;
}

.options {
  display: grid;
  gap: 10px;
}

.option {
  font: inherit;
  text-align: left;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  border: 2px solid var(--line);
  border-radius: 12px;
  background: #fff;
  cursor: pointer;
  transition: transform 0.1s, background 0.2s;
}

.option:hover {
  transform: translateX(4px);
  background: var(--soft);
}

.letter {
  font-weight: 700;
  width: 28px;
  height: 28px;
  display: grid;
  place-items: center;
  border: 2px solid var(--line);
  border-radius: 8px;
  flex-shrink: 0;
}

.option.right {
  background: #d1fadf;
  border-color: var(--good);
}

.option.wrong {
  background: #fee4e2;
  border-color: var(--bad);
}

.option.shake {
  animation: shake 0.3s;
}

.option.dim {
  opacity: 0.45;
}

.option.right,
.option.wrong,
.option.dim {
  cursor: default;
}

@keyframes shake {
  25% {
    transform: translateX(-6px);
  }
  75% {
    transform: translateX(6px);
  }
}

.feedback {
  margin-top: 16px;
  padding: 14px;
  background: var(--soft);
  border-radius: 12px;
}

.good {
  color: var(--good);
}

.bad {
  color: var(--bad);
}

.dots {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 8px;
  margin-top: 20px;
}

.dot {
  font: inherit;
  font-weight: 700;
  width: 34px;
  height: 34px;
  border: 2px solid var(--line);
  border-radius: 999px;
  background: #fff;
  cursor: pointer;
}

.dot.right {
  background: #d1fadf;
  border-color: var(--good);
}

.dot.retry {
  background: #fee4e2;
  border-color: var(--bad);
}

.dot.active {
  box-shadow: 0 0 0 3px var(--yellow);
}

.nav {
  justify-content: space-between;
  margin-top: 16px;
}

.hint {
  text-align: right;
  margin: 8px 0 0;
}

.result {
  max-width: 560px;
  margin: 0 auto;
  text-align: center;
}

.score {
  font-size: 3rem;
  font-weight: 700;
  margin: 0;
}

.center {
  justify-content: center;
}
</style>
