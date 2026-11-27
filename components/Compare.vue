<script setup lang="ts">
/**
 * Two approaches side by side, revealed in three beats: pros, then cons, then the
 * verdict. Built on the same click-driven pattern as StepRow: register the clicks,
 * derive one number, let CSS transitions do the moving.
 *
 *   <Compare
 *     :left="{ name: 'MCP', pros: ['…'], cons: ['…'] }"
 *     :right="{ name: 'REST', pros: ['…'], cons: ['…'] }"
 *     verdict="Edge: MCP" verdictText="One line that says why." />
 */
import { computed, onBeforeUnmount } from 'vue'
import { useSlideContext } from '@slidev/client'

interface Side { name: string; tag?: string; pros: string[]; cons: string[] }

const props = withDefaults(defineProps<{
  left: Side
  right: Side
  verdict?: string
  verdictText?: string
  /** what the run history actually showed — lands with the verdict, so the claim arrives with its proof */
  evidence?: string
  at?: number
}>(), { at: 0 })

const BEATS = 3
const { $clicks, $clicksContext } = useSlideContext()
const key = `compare-${Math.random().toString(36).slice(2)}`
$clicksContext?.register(key, { max: props.at + BEATS, delta: 0 })
onBeforeUnmount(() => $clicksContext?.unregister(key))

const beat = computed(() => Math.max(0, Math.min(BEATS, ($clicks.value ?? 0) - props.at)))
</script>

<template>
  <div class="compare">
    <div class="cols">
      <div v-for="(side, si) in [left, right]" :key="si" class="col" :class="si === 0 ? 'purple' : 'orange'">
        <div class="head">
          <span class="name">{{ side.name }}</span>
          <span v-if="side.tag" class="tag">{{ side.tag }}</span>
        </div>
        <ul class="pros" :class="{ on: beat >= 1 }">
          <li v-for="(p, i) in side.pros" :key="i" :style="{ transitionDelay: `${i * 90}ms` }">{{ p }}</li>
        </ul>
        <ul class="cons" :class="{ on: beat >= 2 }">
          <li v-for="(c, i) in side.cons" :key="i" :style="{ transitionDelay: `${i * 90}ms` }">{{ c }}</li>
        </ul>
      </div>
    </div>
    <div class="verdict" :class="{ on: beat >= 3 }">
      <div class="v-line">
        <span class="v-label">{{ verdict }}</span>
        <span class="v-text">{{ verdictText }}</span>
      </div>
      <div v-if="evidence" class="v-evidence">{{ evidence }}</div>
    </div>
  </div>
</template>

<style scoped>
.compare { margin-top: 18px; }
.cols { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; }
.col { background: var(--c-sand); padding: 18px 22px 8px; border-top: 4px solid var(--c-purple); min-height: 330px; }
.col.orange { border-top-color: var(--c-orange); }
.head { display: flex; align-items: baseline; gap: 12px; margin-bottom: 10px; }
.name { font-family: var(--font-display); font-size: 30px; line-height: 1.1; }
.tag { font-size: 14px; letter-spacing: .06em; text-transform: uppercase; color: var(--text-muted); font-weight: 500; }

ul { list-style: none; margin: 0 0 10px; padding: 0; }
li {
  position: relative; padding-left: 26px; margin: 0 0 7px;
  font-size: 18px; line-height: 1.32;
  opacity: 0; transform: translateY(8px);
  transition: opacity 380ms ease, transform 380ms cubic-bezier(.4, 0, .2, 1);
}
ul.on li { opacity: 1; transform: none; }
/* the deck's global bullet is an orange square; reset it so + and − can take its place */
.compare ul > li::before { position: absolute; left: 2px; top: 0; width: auto; height: auto; background: none; font-weight: 600; font-size: 20px; line-height: 1.25; }
.compare ul.pros > li::before { content: '+'; color: var(--c-green-800); }
.compare ul.cons > li::before { content: '\2212'; color: var(--c-orange); }
.cons { padding-top: 10px; border-top: 1px solid var(--c-warm-light-gray); }

.verdict {
  margin-top: 16px; padding: 10px 20px; border-left: 4px solid var(--c-black);
  opacity: 0; transform: translateY(8px);
  transition: opacity 420ms ease, transform 420ms cubic-bezier(.4, 0, .2, 1);
}
.verdict.on { opacity: 1; transform: none; }
.v-line { display: flex; gap: 16px; align-items: baseline; }
.v-label { font-weight: 600; font-size: 18px; white-space: nowrap; }
.v-text { font-size: 18px; color: var(--text); }

/* the run-history fact behind the verdict: quieter than the claim, but on screen with it */
.v-evidence { margin-top: 4px; font-size: 16px; line-height: 1.35; color: var(--text-muted); }
.v-evidence::before { content: 'In 36 runs: '; font-weight: 500; color: var(--c-orange); }
</style>
