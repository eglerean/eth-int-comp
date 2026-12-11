<script setup lang="ts">
// Ethics / Law Venn (as on the "Ethics is not law" slide) with a third Research circle on top.
// Positions follow slides 21-23 of sources/Research Ethics for Doctoral Students_Spring_2026.pptx,
// in slide pixels (the slide canvas is 980 x 552).
// labels="short": Ethics, Law, Research. labels="full": Research Ethics, Research Compliance, Research Integrity.
defineProps({
  labels: { type: String, default: 'short' },
})
</script>

<template>
  <div class="research-venn">
    <svg viewBox="0 0 980 552" role="img"
      :aria-label="labels === 'full'
        ? 'Venn diagram: three overlapping circles, Research Ethics, Research Compliance and Research Integrity'
        : 'Venn diagram: Ethics and Law overlap, and a third circle, Research, overlaps both'">
      <circle cx="427" cy="314" r="137" class="rv-ethics" />
      <circle cx="496" cy="314" r="137" class="rv-law" />
      <circle cx="457" cy="260" r="137" class="rv-research" />

      <template v-if="labels === 'full'">
        <text x="282" y="300" class="rv-label rv-end" style="fill: #990000">Research</text>
        <text x="282" y="342" class="rv-label rv-end" style="fill: #990000">Ethics</text>
        <text x="640" y="300" class="rv-label" style="fill: #1155CC">Research</text>
        <text x="640" y="342" class="rv-label" style="fill: #1155CC">Compliance</text>
        <text x="457" y="62" class="rv-label rv-mid" style="fill: #00A040">Research</text>
        <text x="457" y="104" class="rv-label rv-mid" style="fill: #00A040">Integrity</text>
      </template>
      <template v-else>
        <text x="282" y="321" class="rv-label rv-end" style="fill: #990000">Ethics</text>
        <text x="640" y="321" class="rv-label" style="fill: #1155CC">Law</text>
        <text x="457" y="104" class="rv-label rv-mid" style="fill: #00A040">Research</text>
      </template>
    </svg>
  </div>
</template>

<style scoped>
/* Covers the whole slide canvas; !important because the theme sets position: relative on slide content */
.research-venn { position: absolute !important; inset: 0; pointer-events: none; }
.research-venn svg { width: 100%; height: 100%; display: block; }
.rv-ethics { fill: #F4CCCC; fill-opacity: 0.45; }
.rv-law { fill: #C9DAF8; fill-opacity: 0.46; }
.rv-research { fill: #92D050; fill-opacity: 0.34; }
.rv-label { font-size: 36px; font-weight: 700; dominant-baseline: middle; }
.rv-end { text-anchor: end; }
.rv-mid { text-anchor: middle; }
</style>
