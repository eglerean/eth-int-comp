<script setup lang="ts">
// "From integrity to misconduct" spectrum, redrawn as SVG after the figure by René Bekkers
// (https://slideplayer.com/slide/7787128/). Layout follows the original image (846 x 500).
const segments = [
  { x: 22, fill: '#0D9444' },  // dark green
  { x: 136, fill: '#8DC63F' }, // light green
  { x: 250, fill: '#D1D3D4' }, // light grey
  { x: 364, fill: '#A7A9AC' }, // grey
  { x: 478, fill: '#808285' }, // dark grey
  { x: 592, fill: '#A97C50' }, // brown
  { x: 706, fill: '#ED1C24' }, // red
]
const segW = 116
</script>

<template>
  <svg class="integrity-spectrum" viewBox="0 0 846 500" role="img"
    aria-label="A spectrum from good research practices (green: ideal, sloppy) through questionable research practices (grey: unconscious bias, conscious bias) to fabrication, falsification and plagiarism (brown and red). A red wedge grows from left to right, and a circle marks the questionable middle.">
    <!-- Drawing order: colour bar and wedge, then the circle, then all text on top -->
    <rect v-for="s in segments" :key="s.x" :x="s.x" y="160" :width="segW" height="52" :fill="s.fill" />

    <!-- Severity wedge, growing from left to right -->
    <polygon points="22,482 822,392 822,482" fill="#BE1E2D" />

    <!-- Circle around the questionable middle -->
    <circle cx="424" cy="252" r="242" class="is-circle" />

    <!-- Group labels above the bar -->
    <text x="22" y="40" class="is-group"><tspan x="22">Good</tspan><tspan x="22" dy="34">Research</tspan><tspan x="22" dy="34">Practices</tspan></text>
    <text x="424" y="40" class="is-group is-mid"><tspan x="424">Questionable</tspan><tspan x="424" dy="34">Research</tspan><tspan x="424" dy="34">Practices</tspan></text>
    <text x="822" y="40" class="is-group is-end"><tspan x="822">Fabrication</tspan><tspan x="822" dy="34">Falsification</tspan><tspan x="822" dy="34">Plagiarism</tspan></text>

    <!-- Labels along the wedge -->
    <text x="22" y="372" class="is-step">'Ideal'</text>
    <text x="150" y="372" class="is-step is-mid">Sloppy</text>
    <text x="300" y="372" class="is-step is-mid">Unconscious bias</text>
    <text x="478" y="372" class="is-step is-mid">Conscious bias</text>
    <text x="640" y="372" class="is-step is-mid">Falsification</text>
    <text x="822" y="372" class="is-step is-end">Fabrication</text>
  </svg>
</template>

<style scoped>
.integrity-spectrum { display: block; height: 100%; width: auto; margin: 0 auto; }
/* White outline behind the text keeps labels readable where the circle crosses them */
.is-group, .is-step { paint-order: stroke; stroke: #FFFFFF; stroke-width: 7px; stroke-linejoin: round; }
.is-group { font-size: 27px; fill: #1A1A1A; }
.is-step { font-size: 19px; fill: #1A1A1A; }
.is-mid { text-anchor: middle; }
.is-end { text-anchor: end; }
.is-circle { fill: none; stroke: #1A1A1A; stroke-width: 4; }
</style>
