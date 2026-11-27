<script setup lang="ts">
/**
 * A stack of bars that arrives one per click, each labelled with the thing that
 * caused it. Built for "this got bigger, and here is what was being asked of it":
 * the bar carries the number, the quote carries the reason.
 *
 *   <GrowthBars :rows="[{ date: 'Fri 13 Nov', ask: '…', value: 1.2 }, …]" />
 *
 * House pattern (see references/interactivity.md): register the clicks, derive one
 * number, let CSS transitions do the moving — including backwards, for free.
 */
import { computed, onBeforeUnmount } from 'vue'
import { useSlideContext } from '@slidev/client'

interface Row { date: string; ask: string; value: number }

const props = withDefaults(defineProps<{
  rows: Row[]
  /** click offset, when something earlier on the slide uses the first clicks */
  at?: number
}>(), { at: 0 })

const { $clicks, $clicksContext } = useSlideContext()
const key = `growthbars-${Math.random().toString(36).slice(2)}`
$clicksContext?.register(key, { max: props.at + props.rows.length - 1, delta: 0 })
onBeforeUnmount(() => $clicksContext?.unregister(key))

/** which row is the newest one on screen: 0 before any click */
const current = computed(() =>
  Math.max(0, Math.min(props.rows.length - 1, ($clicks.value ?? 0) - props.at)))

const max = computed(() => Math.max(...props.rows.map(r => r.value)))

const state = (i: number) => i < current.value ? 'done' : i === current.value ? 'now' : 'next'

/** bars grow from nothing, so the width itself is the animation */
const width = (r: Row, i: number) =>
  i <= current.value ? `${(r.value / max.value) * 100}%` : '0%'
</script>

<template>
  <div class="growth">
    <div v-for="(r, i) in rows" :key="i" class="row" :class="state(i)">
      <div class="date">{{ r.date }}</div>
      <div class="main">
        <div class="ask">“{{ r.ask }}”</div>
        <div class="track"><div class="bar" :style="{ width: width(r, i) }" /></div>
      </div>
      <div class="val">{{ r.value.toFixed(1) }}</div>
    </div>
  </div>
</template>

<style scoped>
.growth { margin-top: 18px; }

.row {
  display: grid; grid-template-columns: 112px 1fr 54px;
  gap: 16px; align-items: center; margin-bottom: 12px;
  transition: opacity 380ms ease, transform 380ms cubic-bezier(.4, 0, .2, 1);
}
/* not reached yet: gone entirely, so the slide builds rather than un-fades */
.row.next { opacity: 0; transform: translateY(8px); }
.row.done { opacity: 0.62; }
.row.now { opacity: 1; }

.date { font-size: 16px; color: var(--text-muted); font-weight: 500; }
.ask { font-size: 16px; line-height: 1.25; margin-bottom: 5px; }
.row.now .ask { color: var(--c-black); }

.track { height: 16px; background: var(--c-warm-light-gray); }
.bar {
  height: 100%; background: var(--c-orange);
  transition: width 620ms cubic-bezier(.4, 0, .2, 1);
}

.val { font-size: 25px; font-weight: 300; text-align: right; font-variant-numeric: tabular-nums; }
.row.now .val { color: var(--c-orange); }
</style>
