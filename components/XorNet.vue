<script setup>
import { ref, computed } from 'vue'

// The four XOR inputs and a fixed network with weights of +1 and -1.
const relu = z => Math.max(0, z)
const rows = [[1, 1], [-1, -1], [1, -1], [-1, 1]].map(([x1, x2]) => {
  const h1 = relu(x1 + x2)
  const h2 = relu(-x1 - x2)
  const score = h1 + h2 - 1
  return { x1, x2, h1, h2, score, colour: score > 0 ? 'blue' : 'orange' }
})
const selected = ref(0)
const row = computed(() => rows[selected.value])
const num = v => String(v).replace('-', '−')
const fill = computed(() => row.value.colour === 'blue' ? '#2563eb' : '#ea580c')

const edges = [
  { from: [40, 55], to: [200, 55], w: '+1', at: [96, 48] },
  { from: [40, 55], to: [200, 135], w: '−1', at: [76, 91] },
  { from: [40, 135], to: [200, 55], w: '+1', at: [76, 108] },
  { from: [40, 135], to: [200, 135], w: '−1', at: [96, 152] },
  { from: [200, 55], to: [370, 95], w: '+1', at: [290, 66] },
  { from: [200, 135], to: [370, 95], w: '+1', at: [290, 134] },
].map(({ from: [a, b], to: [c, d], ...e }) => {
  const n = Math.hypot(c - a, d - b)
  const ux = (c - a) / n, uy = (d - b) / n
  return { ...e, x1: a + ux * 23, y1: b + uy * 23, x2: c - ux * 25, y2: d - uy * 25 }
})
</script>

<template>
  <div class="xornet">
    <svg viewBox="0 0 470 202" role="img" aria-label="Network with two inputs, two ReLU hidden units and one output, showing the values for the selected input">
      <defs>
        <marker id="xor-arrow" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0L8 4L0 8z" fill="#64748b" /></marker>
      </defs>
      <g v-for="(e, i) in edges" :key="i">
        <line :x1="e.x1" :y1="e.y1" :x2="e.x2" :y2="e.y2" stroke="#64748b" stroke-width="1.6" marker-end="url(#xor-arrow)" />
        <text :x="e.at[0]" :y="e.at[1]" class="weight">{{ e.w }}</text>
      </g>
      <g class="node">
        <circle cx="40" cy="55" r="22" stroke="#2563eb" /><text x="40" y="61">{{ num(row.x1) }}</text>
        <circle cx="40" cy="135" r="22" stroke="#2563eb" /><text x="40" y="141">{{ num(row.x2) }}</text>
        <circle cx="200" cy="55" r="22" stroke="#7c3aed" /><text x="200" y="61">{{ row.h1 }}</text>
        <circle cx="200" cy="135" r="22" stroke="#7c3aed" /><text x="200" y="141">{{ row.h2 }}</text>
        <circle cx="370" cy="95" r="24" :style="{ fill, stroke: fill }" /><text x="370" y="101" style="fill:white">{{ num(row.score) }}</text>
      </g>
      <text x="200" y="20" class="calc">h₁ = ReLU({{ num(row.x1) }} + {{ num(row.x2) }}) = {{ row.h1 }}</text>
      <text x="200" y="176" class="calc">h₂ = ReLU({{ num(-row.x1) }} + {{ num(-row.x2) }}) = {{ row.h2 }}</text>
      <text x="370" y="142" class="calc">{{ row.h1 }} + {{ row.h2 }} − 1 = {{ num(row.score) }}</text>
      <text x="370" y="160" class="calc" :style="{ fill, fontWeight: 700 }">{{ row.colour }}</text>
      <text x="40" y="197" class="layer">input x₁, x₂</text>
      <rect x="96" y="183" width="208" height="19" rx="9.5" fill="#ede9fe" />
      <text x="200" y="197" class="relu"><tspan font-weight="700">ReLU</tspan> layer: keep if positive, else 0</text>
      <text x="370" y="197" class="layer" style="fill:#059669">output</text>
    </svg>

    <table>
      <thead><tr><th>inputs</th><th>h₁, h₂</th><th>h₁ + h₂ − 1</th><th>colour</th></tr></thead>
      <tbody>
        <tr v-for="(r, i) in rows" :key="i" :class="{ on: i === selected }" tabindex="0" @click="selected = i" @keydown.enter="selected = i">
          <td>({{ num(r.x1) }}, {{ num(r.x2) }})</td>
          <td>{{ r.h1 }}, {{ r.h2 }}</td>
          <td>{{ num(r.score) }}</td>
          <td :style="{ color: r.colour === 'blue' ? '#2563eb' : '#ea580c', fontWeight: 700 }">{{ r.colour }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.xornet svg { width: 100%; display: block; font-family: Inter, Helvetica, Arial, sans-serif; }
.xornet text { text-anchor: middle; fill: #172554; }
.weight { font-size: 14px; font-weight: 700; fill: #c2410c !important; }
.node circle { fill: white; stroke-width: 2.5; }
.node text { font-size: 17px; font-weight: 700; }
.calc { font-size: 14px; }
.relu { font-size: 12.5px; fill: #6d28d9 !important; }
.layer { font-size: 12px; fill: #475569 !important; }
.xornet table { width: 100%; font-size: 13px; margin: 4px 0; }
.xornet th, .xornet td { padding: 1px 8px; line-height: 1.5; text-align: center; }
.xornet tbody tr { cursor: pointer; }
.xornet tbody tr:hover { background: #f1f5f9; }
.xornet tbody tr.on { background: #ede9fe; }
</style>
