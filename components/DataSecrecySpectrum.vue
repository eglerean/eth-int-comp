<script setup lang="ts">
// Data secrecy on the integrity-misconduct spectrum, redrawn as SVG after the figure in
// "Is withholding your data simply bad science, or should it fall under scientific misconduct?"
// (LSE Impact Blog, 2015). Layout follows the original image (720 x 360).
const segments = [
  { x: 0, fill: '#008000' },   // dark green
  { x: 120, fill: '#1DB31D' }, // green
  { x: 240, fill: '#D9D9D9' }, // light grey
  { x: 360, fill: '#A6A6A6' }, // grey
  { x: 480, fill: '#595959' }, // dark grey
  { x: 600, fill: '#FF0000' }, // red
]
const lists = [
  { x: 62, items: ['Open data', 'Open code', 'Pre-registration', 'Version control'] },
  { x: 328, items: ['P-hacking', 'Data leakage (ML)', 'Sloppy statistics', 'Peer review abuse', 'Inappropriate research design', 'Not answering to replicators', 'Lying about authorships'] },
  { x: 616, items: ['Fabrication', 'Falsification', 'Plagiarism'] },
]
</script>

<template>
  <svg class="data-secrecy" viewBox="0 0 720 377" role="img"
    aria-label="A spectrum from gold standard research integrity (green: open data, open code, pre-registration, version control) through questionable research practices (grey: p-hacking, data leakage in machine learning, sloppy statistics, peer review abuse, inappropriate research design, not answering to replicators, lying about authorships) to scientific misconduct (red: fabrication, falsification, plagiarism). A circle marks data secrecy at the border between questionable practices and misconduct.">
    <!-- Drawing order: colour bar, then the circle, then all text on top -->
    <rect v-for="s in segments" :key="s.x" :x="s.x" y="92" width="120" height="56" :fill="s.fill" />

    <circle cx="532" cy="178" r="74" class="ds-circle" />

    <!-- Group headings above the bar -->
    <text x="120" y="30" class="ds-head"><tspan x="120">Gold Standard</tspan><tspan x="120" dy="26">Research Integrity</tspan></text>
    <text x="420" y="30" class="ds-head"><tspan x="420">Questionable Research</tspan><tspan x="420" dy="26">Practices</tspan></text>
    <text x="656" y="30" class="ds-head"><tspan x="656">Scientific</tspan><tspan x="656" dy="26">Misconduct</tspan></text>

    <text x="532" y="184" class="ds-circle-label">Data secrecy</text>

    <!-- Examples under each part of the bar -->
    <text v-for="l in lists" :key="l.x" :x="l.x" y="232" class="ds-item">
      <tspan v-for="(item, i) in l.items" :key="item" :x="l.x" :dy="i === 0 ? 0 : 21">{{ item }}</tspan>
    </text>
  </svg>
</template>

<style scoped>
.data-secrecy { display: block; height: 100%; width: auto; margin: 0 auto; }
/* White outline behind the text keeps it readable where the circle crosses it */
.ds-head, .ds-circle-label, .ds-item { paint-order: stroke; stroke: #FFFFFF; stroke-width: 6px; stroke-linejoin: round; fill: #1A1A1A; }
.ds-head { font-size: 19px; font-weight: 700; text-anchor: middle; }
.ds-circle-label { font-size: 15px; font-weight: 700; text-anchor: middle; }
.ds-item { font-size: 15px; }
.ds-circle { fill: none; stroke: #1A1A1A; stroke-width: 2.5; }
</style>
