<script setup lang="ts">
/**
 * "The Orchestrators" series title, rebuilt from slide 1 of the Orchestrators template
 * (Blog_Orchestrators_Template.pptx): left-aligned serif title and grey subtitle, black
 * wordmark top right, and the series' purple dome rising from the bottom edge.
 * Positions are the template's, scaled from its 900 pt width to the 1280 px canvas.
 */
</script>

<template>
  <div class="slidev-layout orchestrators">
    <img class="dome" src="/brand/orchestrators-dome.png" alt="">
    <div class="logo"><CamundaLogo variant="black" :height="50" /></div>
    <div class="inner"><slot /></div>
  </div>
</template>

<style scoped>
.orchestrators { background: var(--c-white); padding: 0; }
.dome { position: absolute; left: 0; bottom: 0; width: 100%; height: 640px; object-fit: cover; object-position: center bottom; pointer-events: none; }
.logo { position: absolute; left: 1056px; top: 67px; line-height: 0; }
.inner { position: relative; z-index: 1; padding: 60px 0 0 68px; }
.inner :deep(h1) { font-size: 109px; line-height: 1.1; margin: 0 0 22px; max-width: none; }
.inner :deep(p) { font-size: 48px; line-height: 1.2; color: var(--c-mid-gray); margin: 0 0 0 17px; max-width: none; }
</style>
