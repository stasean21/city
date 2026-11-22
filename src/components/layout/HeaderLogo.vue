<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import glyphs from '../../data/logo-glyphs.json'

const HOLD = 5.5   // сколько слово стоит на месте, с
const SHIFT = 3500 // насколько слово уезжает влево за слэш, единицы viewBox

const [m, slash] = glyphs.mark
const root = ref(null)

let mm = null
let tl = null
let disposed = false

function onVisibility() {
  if (!tl) return
  if (document.hidden) tl.pause()
  else tl.resume()
}

onMounted(async () => {
  const { gsap } = await import('gsap')
  if (disposed || !root.value) return

  const en = [...root.value.querySelectorAll('.header-logo__en')]
  const ru = [...root.value.querySelectorAll('.header-logo__ru')]
  const enX = glyphs.en.map((g) => g.x)
  const ruX = glyphs.ru.map((g) => g.x)

  mm = gsap.matchMedia()

  mm.add('(prefers-reduced-motion: no-preference)', () => {
    // слово уходит под слэш влево, другое выходит из-под него; буквы — вместе
    const swap = (outEls, outX, inEls, inX) => {
      const t = gsap.timeline()
      t.to(outEls, { x: (i) => outX[i] - SHIFT, duration: 0.42, ease: 'power2.in' })
      t.set(outEls, { autoAlpha: 0 })
      t.set(inEls, { autoAlpha: 1, x: (i) => inX[i] - SHIFT })
      t.to(inEls, { x: (i) => inX[i], duration: 0.62, ease: 'power3.out' })
      return t
    }

    tl = gsap.timeline({ repeat: -1, delay: HOLD, paused: document.hidden })
    tl.add(swap(en, enX, ru, ruX))
    tl.add(swap(ru, ruX, en, enX), `+=${HOLD}`)
    tl.to({}, { duration: HOLD })

    return () => {
      tl = null
    }
  })

  mm.add('(prefers-reduced-motion: reduce)', () => {
    gsap.set(en, { autoAlpha: 0 })
    gsap.set(ru, { autoAlpha: 1 })
  })

  document.addEventListener('visibilitychange', onVisibility)
})

onUnmounted(() => {
  disposed = true
  document.removeEventListener('visibilitychange', onVisibility)
  mm?.revert()
  mm = null
  tl = null
})
</script>

<template>
  <svg
    ref="root"
    class="header-logo"
    viewBox="0 0 4712 1275"
    width="4712"
    height="1275"
    role="img"
    aria-label="m/design"
  >
    <title>m/design</title>
    <defs>
      <clipPath id="header-logo-clip">
        <polygon points="1306,140 5000,140 5000,1245 941,1245" />
      </clipPath>
    </defs>
    <!-- обрезка в координатах viewBox, поэтому снаружи translate -->
    <g clip-path="url(#header-logo-clip)">
      <g transform="translate(0 970)" class="header-logo__ink">
        <g
          v-for="g in glyphs.en"
          :key="'en' + g.ch + g.x"
          class="header-logo__en"
          :transform="`translate(${g.x} 0)`"
        >
          <path :d="g.d" transform="scale(1 -1)" />
        </g>
        <g
          v-for="g in glyphs.ru"
          :key="'ru' + g.ch + g.x"
          class="header-logo__ru"
          :transform="`translate(${g.x} 0)`"
          style="opacity: 0; visibility: hidden"
        >
          <path :d="g.d" transform="scale(1 -1)" />
        </g>
      </g>
    </g>
    <g transform="translate(0 970)">
      <g class="header-logo__ink" :transform="`translate(${m.x} 0)`">
        <path :d="m.d" transform="scale(1 -1)" />
      </g>
      <g class="header-logo__slash" :transform="`translate(${slash.x} 0)`">
        <path :d="slash.d" transform="scale(1 -1)" />
      </g>
    </g>
  </svg>
</template>

<style scoped>
.header-logo {
  display: block;
  height: var(--logo-h);
  width: auto;
}

.header-logo__ink {
  fill: var(--ink);
}

.header-logo__slash {
  fill: var(--accent);
}
</style>
