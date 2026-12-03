<script setup>
import L from 'leaflet'
// Agrega rotación a Leaflet (setBearing, giroscopio) vía L.Map.include.
import 'leaflet-rotate'
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
// Íconos como SVG en línea (se pueden rotar y llevar contorno).
import dotSvg from 'bootstrap-icons/icons/circle-fill.svg?raw'
import { SHAPES, shapeOf, TOWER_SVG } from '../aircraftShapes'
import { M_PER_NM } from '../format'
import TOWERS from '../towers.json'

const props = defineProps({
  aircraft: { type: Array, required: true },
  config: { type: Object, default: null },
  selectedHex: { type: String, default: null },
})
const emit = defineEmits(['select'])

const container = ref(null)

// Los objetos de Leaflet NO se guardan en estado reactivo de Vue.
let map = null
let zoneCircle = null
let queryCircle = null
const markers = new Map() // hex -> { marker, key, label }
let lastAreaKey = null

const BASE_LAYERS = {
  terrain: {
    name: 'Terreno (OpenTopoMap)',
    url: 'https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png',
    options: {
      maxZoom: 17,
      subdomains: 'abc',
      attribution:
        'Mapa: &copy; <a href="https://www.openstreetmap.org/copyright" target="_blank" rel="noopener">colaboradores de OpenStreetMap</a>, SRTM | Estilo: &copy; <a href="https://opentopomap.org" target="_blank" rel="noopener">OpenTopoMap</a> (CC-BY-SA)',
    },
  },
  streets: {
    name: 'Calles (OpenStreetMap)',
    url: 'https://tile.openstreetmap.org/{z}/{x}/{y}.png',
    options: {
      maxZoom: 19,
      attribution:
        '&copy; <a href="https://www.openstreetmap.org/copyright" target="_blank" rel="noopener">colaboradores de OpenStreetMap</a>',
    },
  },
}

function savedBaseLayer() {
  try {
    return localStorage.getItem('avion.baseLayer') || 'terrain'
  } catch {
    return 'terrain'
  }
}

function headingOf(ac) {
  return typeof ac.track === 'number' ? ac.track : typeof ac.true_heading === 'number' ? ac.true_heading : null
}

function iconKey(ac) {
  const h = headingOf(ac)
  return [h === null ? 'x' : Math.round(h), shapeOf(ac), ac.inside && !ac.excluded, ac.alt_baro === 'ground', ac.hex === props.selectedHex, ac.hex === flashHex].join('|')
}

function makeIcon(ac) {
  const h = headingOf(ac)
  const classes = ['ac-icon']
  if (ac.inside && !ac.excluded) classes.push('inside') // los que no dan alerta no se pintan de rojo
  if (ac.alt_baro === 'ground') classes.push('ground')
  if (ac.hex === props.selectedHex) classes.push('selected')
  if (ac.hex === flashHex) classes.push('flash')
  // Los dibujos apuntan al norte y se rotan según el rumbo. Un avión sin rumbo
  // es un punto; helicópteros, drones, etc. sin rumbo (suelen estar quietos)
  // muestran su forma sin rotar, para que se reconozcan igual.
  const kind = shapeOf(ac)
  const def = SHAPES[kind]
  classes.push(`shape-${kind}`)
  let shape
  if (h === null && kind === 'jet') {
    classes.push('no-heading')
    shape = dotSvg
  } else if (h === null || def.fixed) {
    shape = def.svg
  } else {
    shape = def.svg.replace('<svg', `<svg style="transform: rotate(${h}deg)"`)
  }
  return L.divIcon({ className: '', html: `<div class="${classes.join(' ')}">${shape}</div>`, iconSize: [28, 28], iconAnchor: [14, 14] })
}

function labelOf(ac) {
  return ac.flight || ac.registration || ac.hex.toUpperCase()
}

function syncMarkers() {
  if (!map) return
  const seen = new Set()
  for (const ac of props.aircraft) {
    seen.add(ac.hex)
    const pos = [ac.lat, ac.lon]
    const key = iconKey(ac)
    const label = labelOf(ac)
    let entry = markers.get(ac.hex)
    if (!entry) {
      // rotateWithView: el avión gira junto con el mapa y sigue apuntando a su rumbo.
      const marker = L.marker(pos, { icon: makeIcon(ac), riseOnHover: true, keyboard: false, rotateWithView: true })
        .bindTooltip(label, { permanent: true, direction: 'right', offset: [12, 0], className: 'ac-label' })
        .on('click', () => emit('select', ac.hex))
        .addTo(map)
      markers.set(ac.hex, { marker, key, label })
      continue
    }
    entry.marker.setLatLng(pos)
    if (entry.key !== key) {
      entry.marker.setIcon(makeIcon(ac))
      entry.key = key
    }
    if (entry.label !== label) {
      entry.marker.setTooltipContent(label)
      entry.label = label
    }
    entry.marker.setZIndexOffset(ac.hex === props.selectedHex ? 1000 : ac.inside ? 500 : 0)
    entry.marker.getTooltip()?.getElement()?.classList.toggle('selected', ac.hex === props.selectedHex)
  }
  for (const [hex, entry] of markers) {
    if (!seen.has(hex)) {
      entry.marker.remove()
      markers.delete(hex)
    }
  }
}

// Rosa de los vientos: gira con el mapa. Arrastrarla con el mouse (o el dedo)
// rota el mapa; un clic sin arrastrar vuelve el norte arriba.
const COMPASS_SVG = `<svg viewBox="-26 -26 52 52" aria-hidden="true">
  <g class="needle">
    <polygon points="0,-11 3.5,0 -3.5,0" fill="#dc3545" />
    <polygon points="0,11 3.5,0 -3.5,0" fill="#adb5bd" />
  </g>
  <circle r="1.8" fill="#212529" />
  <text y="-17" class="north">N</text>
  <text x="17">E</text>
  <text y="17">S</text>
  <text x="-17">O</text>
</svg>`

// Mientras se gira o se hace zoom con gestos (dos dedos o arrastrando la rosa),
// los círculos de la zona y del área se ocultan y vuelven al soltar.
const GESTURE_CLASS = 'gesturing'
let gestureTimer = null

function setGesturing(m, on) {
  clearTimeout(gestureTimer)
  const el = m.getContainer()
  if (on) el.classList.add(GESTURE_CLASS)
  // Al soltar se espera a que termine la animación del zoom de Leaflet.
  else gestureTimer = setTimeout(() => el.classList.remove(GESTURE_CLASS), 300)
}

function watchTouchGestures(m) {
  const el = m.getContainer()
  // En fase de captura: Leaflet frena la propagación de algunos eventos táctiles.
  const opts = { capture: true, passive: true }
  el.addEventListener('touchstart', (e) => e.touches.length >= 2 && setGesturing(m, true), opts)
  const end = (e) => e.touches.length === 0 && el.classList.contains(GESTURE_CLASS) && setGesturing(m, false)
  el.addEventListener('touchend', end, opts)
  el.addEventListener('touchcancel', end, opts)
}

const CompassControl = L.Control.extend({
  options: { position: 'topleft' },
  onAdd(map) {
    const div = L.DomUtil.create('div', 'leaflet-bar compass-control')
    div.title = 'Arrastrar para rotar el mapa · clic: norte arriba'
    div.innerHTML = COMPASS_SVG
    // Las letras quedan fijas; solo la aguja gira y marca dónde está el norte real.
    const needle = div.querySelector('.needle')
    const sync = () => needle.setAttribute('transform', `rotate(${map.getBearing()})`)
    map.on('rotate', sync)
    sync()

    // Ángulo del puntero alrededor del centro de la rosa, en grados horarios desde arriba.
    const angleAt = (e) => {
      const r = div.getBoundingClientRect()
      return (Math.atan2(e.clientX - (r.left + r.width / 2), r.top + r.height / 2 - e.clientY) * 180) / Math.PI
    }
    let drag = null
    div.addEventListener('pointerdown', (e) => {
      e.preventDefault()
      div.setPointerCapture(e.pointerId)
      drag = { start: angleAt(e), bearing: map.getBearing(), x: e.clientX, y: e.clientY, moved: false }
    })
    div.addEventListener('pointermove', (e) => {
      if (!drag) return
      // Umbral en píxeles, no en grados: cerca del centro un temblor mínimo del
      // mouse son muchos grados y el clic dejaba de contar como "norte arriba".
      if (!drag.moved && Math.hypot(e.clientX - drag.x, e.clientY - drag.y) < 6) return
      const delta = angleAt(e) - drag.start
      drag.moved = true
      setGesturing(map, true)
      setGyro(map, false)
      map.setBearing(drag.bearing + delta)
    })
    const end = () => {
      if (drag && !drag.moved) {
        setGyro(map, false)
        map.setBearing(0)
      }
      if (drag?.moved) setGesturing(map, false)
      drag = null
    }
    div.addEventListener('pointerup', end)
    div.addEventListener('pointercancel', () => {
      if (drag?.moved) setGesturing(map, false)
      drag = null
    })
    // Un clic en la brújula no debe deseleccionar la aeronave ni arrastrar el mapa.
    L.DomEvent.disableClickPropagation(div)
    return div
  },
})

// Celulares: el mapa sigue la brújula del dispositivo (como Google Maps). Arranca
// activado; si el usuario lo apaga con el botón, se recuerda.
const gyroOn = ref(false)
const GYRO_PREF = 'avion.gyro'
const ORIENTATION_EVENT = 'ondeviceorientationabsolute' in window ? 'deviceorientationabsolute' : 'deviceorientation'
const needsPermission = () => typeof window.DeviceOrientationEvent?.requestPermission === 'function'

// Rumbo hacia donde apunta la parte de ARRIBA DE LA PANTALLA, en grados horarios
// desde el norte; null si el navegador no da una orientación respecto del norte.
function deviceHeading(e, screenAngle) {
  let h
  if (typeof e.webkitCompassHeading === 'number') h = e.webkitCompassHeading // iOS
  else if (e.absolute && typeof e.alpha === 'number') h = 360 - e.alpha // Android: alpha es antihorario
  else return null // orientación relativa (arbitraria): no sirve como brújula
  // Celular acostado: la pantalla gira y su "arriba" es otro borde del equipo.
  return (((h + screenAngle) % 360) + 360) % 360
}

const screenAngle = () => screen.orientation?.angle ?? window.orientation ?? 0

async function setGyro(m, on, { remember = false } = {}) {
  if (remember) {
    try {
      localStorage.setItem(GYRO_PREF, on ? 'on' : 'off')
    } catch {
      /* sin almacenamiento */
    }
  }
  if (on && needsPermission()) {
    // iOS pide permiso explícito, y solo dentro de un gesto del usuario. La
    // respuesta no decide: algunos navegadores dicen "denied" y aun así mandan
    // datos. Si no llegan lecturas, el temporizador de abajo lo apaga.
    try {
      await window.DeviceOrientationEvent.requestPermission()
    } catch {
      /* sin gesto o sin soporte */
    }
  }
  if (m._gyro) {
    window.removeEventListener(ORIENTATION_EVENT, m._gyro.listener)
    clearTimeout(m._gyro.timer)
    m._gyro = null
  }
  if (on) {
    let got = false
    const listener = L.Util.throttle((e) => {
      const h = deviceHeading(e, screenAngle())
      if (h === null) return
      got = true
      m.setBearing(-h)
    }, 100)
    window.addEventListener(ORIENTATION_EVENT, listener)
    // Sin lecturas con norte en 3 s (equipo sin brújula): se apaga solo.
    const timer = setTimeout(() => !got && setGyro(m, false), 3000)
    m._gyro = { listener, timer }
  }
  gyroOn.value = on
  m.fire('gyrochange')
}

function startGyroIfWanted(m) {
  let pref = null
  try {
    pref = localStorage.getItem(GYRO_PREF)
  } catch {
    /* sin almacenamiento */
  }
  if (pref === 'off') return
  // iOS solo da permiso dentro de un gesto: se pide con el primer toque al mapa.
  if (needsPermission()) m.getContainer().addEventListener('touchend', () => setGyro(m, true), { once: true })
  else setGyro(m, true)
}

const GyroControl = L.Control.extend({
  options: { position: 'topleft' },
  onAdd(map) {
    const div = L.DomUtil.create('div', 'leaflet-bar gyro-control')
    const btn = L.DomUtil.create('a', '', div)
    btn.href = '#'
    btn.role = 'button'
    btn.innerHTML = '<i class="bi bi-phone-vibrate" aria-hidden="true"></i>'
    const sync = () => {
      btn.classList.toggle('active', gyroOn.value)
      btn.title = gyroOn.value ? 'Rotación por giroscopio: activada' : 'Rotar el mapa con el giroscopio'
      btn.setAttribute('aria-label', btn.title)
      btn.setAttribute('aria-pressed', gyroOn.value)
    }
    map.on('gyrochange', sync)
    sync()
    L.DomEvent.disableClickPropagation(div)
    L.DomEvent.on(btn, 'click', (e) => {
      L.DomEvent.preventDefault(e)
      setGyro(map, !gyroOn.value, { remember: true })
    })
    return div
  },
})

// Solo en dispositivos táctiles con sensor de orientación (celulares, tablets).
const hasGyro = 'DeviceOrientationEvent' in window && window.matchMedia('(pointer: coarse)').matches

// Dibuja la zona y limita la vista al área de la consulta (no es un mapa global).
function syncArea() {
  if (!map || !props.config) return
  const { zone, query_radius_nm } = props.config
  const center = L.latLng(zone.lat, zone.lon)

  if (!zoneCircle) {
    zoneCircle = L.circle(center, {
      radius: zone.radius_nm * M_PER_NM,
      color: '#dc3545',
      weight: 2.5,
      fillColor: '#dc3545',
      fillOpacity: 0.12,
      interactive: false,
      className: 'area-circle',
    }).addTo(map)
    queryCircle = L.circle(center, {
      radius: query_radius_nm * M_PER_NM,
      // Límite del área consultada: visible sobre el terreno (ver referencia del panel).
      color: '#212529',
      weight: 2,
      opacity: 0.75,
      dashArray: '10 8',
      fill: false,
      interactive: false,
      className: 'area-circle',
    }).addTo(map)
  } else {
    zoneCircle.setLatLng(center).setRadius(zone.radius_nm * M_PER_NM)
    queryCircle.setLatLng(center).setRadius(query_radius_nm * M_PER_NM)
  }

  const areaKey = [zone.lat, zone.lon, query_radius_nm].join(',')
  if (areaKey === lastAreaKey) return
  const first = lastAreaKey === null
  lastAreaKey = areaKey

  const area = applyViewLimits()
  map.fitBounds(area, { animate: !first })
}

// Vista inicial: el área de cobertura (círculo punteado) más un margen chico.
// En esta versión el mapa se puede mover y alejar libremente.
const COVERAGE_MARGIN = 0.15

function coverageBounds() {
  const { zone, query_radius_nm } = props.config
  const sizeM = 2 * query_radius_nm * M_PER_NM * (1 + COVERAGE_MARGIN)
  return L.latLng(zone.lat, zone.lon).toBounds(sizeM)
}

function applyViewLimits() {
  if (!map || !props.config) return null
  return coverageBounds()
}

// Aeropuertos con torre de control (datos de OurAirports, frecuencias TWR).
function towerLayer() {
  const icon = L.divIcon({ className: 'tower-icon', html: TOWER_SVG, iconSize: [26, 26], iconAnchor: [13, 13] })
  return L.layerGroup(
    TOWERS.map((t) => {
      const freqs = t.twr.map((f) => `${f} MHz`).join(' · ')
      return L.marker([t.lat, t.lon], { icon, keyboard: false, zIndexOffset: -1000, title: `Torre ${t.icao}` }).bindTooltip(
        `<b>Torre ${t.icao}</b><br>${t.name.replace(/[<>&]/g, '')}<br>${freqs}`,
      )
    }),
  )
}

onMounted(() => {
  // Zoom entero: con zoom fraccionario Leaflet deja líneas visibles entre
  // teselas en todos los navegadores (probado en Chromium, Firefox y WebKit).
  map = L.map(container.value, {
    zoomControl: true,
    worldCopyJump: false,
    maxBoundsViscosity: 1.0,
    // Libre, pero sin alejarse tanto que el mundo quede más chico que la pantalla
    // ni pasarse de los polos (ahí no hay mapa).
    minZoom: 4,
    maxBounds: [
      [-85, -540],
      [85, 540],
    ],
    rotate: true,
    rotateControl: false, // se usa la rosa de los vientos propia
    touchRotate: true, // giro con dos dedos
    compassBearing: false, // el de leaflet-rotate no corrige el celular acostado: se usa setGyro
  })
  map.attributionControl.setPrefix('<a href="https://leafletjs.com" target="_blank" rel="noopener">Leaflet</a>')
  map.attributionControl.addAttribution(
    'Aeronaves: <a href="https://adsb.fi/" target="_blank" rel="noopener">adsb.fi</a>',
  )

  const layers = {}
  for (const [id, def] of Object.entries(BASE_LAYERS)) {
    layers[def.name] = L.tileLayer(def.url, def.options)
    layers[def.name]._avionId = id
  }
  const initial = BASE_LAYERS[savedBaseLayer()] || BASE_LAYERS.terrain
  layers[initial.name].addTo(map)
  const towers = towerLayer().addTo(map)
  L.control.layers(layers, { 'Torres de control': towers }, { position: 'topright' }).addTo(map)
  L.control.scale({ metric: true, imperial: false, maxWidth: 160 }).addTo(map)
  // Nivel de zoom actual, encima de la escala (Leaflet apila hacia arriba).
  const zoomLabel = new (L.Control.extend({
    options: { position: 'bottomleft' },
    onAdd(m) {
      const el = L.DomUtil.create('div', 'leaflet-control zoom-label')
      const update = () => (el.textContent = `Zoom ${m.getZoom()} de ${m.getMaxZoom()}`)
      m.on('zoomend baselayerchange', update)
      update()
      return el
    },
  }))()
  zoomLabel.addTo(map)
  new CompassControl().addTo(map)
  watchTouchGestures(map)
  if (hasGyro) {
    new GyroControl().addTo(map)
    startGyroIfWanted(map)
  }
  map.on('baselayerchange', (e) => {
    try {
      localStorage.setItem('avion.baseLayer', e.layer._avionId)
    } catch {
      /* sin almacenamiento */
    }
  })
  map.on('click', () => emit('select', null))

  if (props.config) syncArea()
  else map.setView([-35.11, -58.73], 9)
  syncMarkers()
})

onBeforeUnmount(() => {
  if (map) setGyro(map, false)
  clearTimeout(gestureTimer)
  clearTimeout(flashTimer)
  map?.remove()
  map = null
  markers.clear()
  zoneCircle = queryCircle = null
  lastAreaKey = null
})

watch(() => props.config, syncArea, { deep: true })
watch([() => props.aircraft, () => props.selectedHex], syncMarkers)

// Centra el mapa en la aeronave. Con zoom (al venir de una alerta) también se
// acerca y la hace titilar. Devuelve false si la aeronave no está en el mapa.
const FOCUS_ZOOM = 10
const FLASH_MS = 3000
let flashHex = null // aeronave que destella (va en el ícono: sobrevive a setIcon)
let flashTimer = null

function focus(hex, { zoom = false } = {}) {
  const entry = markers.get(hex)
  if (!entry || !map) return false
  if (!zoom) {
    map.panTo(entry.marker.getLatLng())
    return true
  }
  map.setView(entry.marker.getLatLng(), Math.max(map.getZoom(), FOCUS_ZOOM))
  flashHex = hex
  entry.key = null // fuerza a redibujar el ícono con el destello
  syncMarkers()
  clearTimeout(flashTimer)
  flashTimer = setTimeout(() => (flashHex = null), FLASH_MS)
  return true
}

defineExpose({ focus })
</script>

<template>
  <div ref="container" class="aircraft-map" />
</template>

<style>
.zoom-label {
  background: rgb(255 255 255 / 0.85);
  border: 2px solid #777;
  border-bottom: none;
  padding: 1px 5px;
  font-size: 11px;
  font-weight: 600;
  color: #333;
  margin-bottom: 0 !important;
}
.tower-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fff;
  background: #1f3a5f;
  border: 2px solid #fff;
  border-radius: 6px;
  box-shadow: 0 1px 3px rgb(0 0 0 / 0.4);
}
.tower-icon svg {
  width: 16px;
  height: 16px;
}
.aircraft-map.gesturing .area-circle {
  display: none;
}
.aircraft-map {
  width: 100%;
  height: 100%;
  background: var(--bs-tertiary-bg);
}
/* Controles más grandes que los de Leaflet por defecto, para leerlos y tocarlos fácil. */
.aircraft-map .leaflet-control-zoom a {
  width: 40px;
  height: 40px;
  line-height: 40px;
  font-size: 26px;
}
.aircraft-map .compass-control {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: #fff;
}
/* Centrada bajo el zoom: 56 px de ancho (borde incluido) contra 44 px de la barra de
   zoom, así que se corre 6 px a la izquierda del margen de 10 px de Leaflet. */
.aircraft-map .leaflet-left .compass-control {
  margin-left: 4px;
}
.aircraft-map .compass-control {
  cursor: grab;
  touch-action: none;
}
.compass-control svg {
  display: block;
  width: 100%;
  height: 100%;
}
.aircraft-map .gyro-control a {
  width: 40px;
  height: 40px;
  line-height: 40px;
  font-size: 22px;
}
.aircraft-map .gyro-control a.active {
  background: var(--bs-primary);
  color: #fff;
}
.compass-control text {
  font-size: 9px;
  font-weight: 600;
  fill: var(--bs-secondary-color);
  text-anchor: middle;
  dominant-baseline: central;
}
.compass-control text.north {
  font-size: 11px;
  font-weight: 700;
  fill: #dc3545;
}
.aircraft-map .leaflet-control-scale-line {
  font-size: 14px;
  font-weight: 600;
  padding: 2px 8px;
  border-width: 3px;
  line-height: 1.4;
}
/* Pantallas chicas: la atribución ocupa todo el ancho, así que va más chica y
   la escala se sube para que no queden encimadas. */
@media (max-width: 575.98px) {
  .aircraft-map .leaflet-control-attribution {
    font-size: 10px;
    line-height: 1.3;
  }
  .aircraft-map .leaflet-bottom.leaflet-left {
    bottom: 28px;
  }
}
.ac-icon {
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}
.ac-icon svg {
  width: 24px;
  height: 24px;
  color: var(--bs-primary);
  stroke: #fff;
  stroke-width: 0.7px;
  paint-order: stroke fill;
  filter: drop-shadow(0 1px 1px rgba(0, 0, 0, 0.45));
}
.ac-icon.no-heading svg {
  width: 12px;
  height: 12px;
  stroke-width: 1.5px;
}
.ac-icon.shape-light svg,
.ac-icon.shape-heli svg,
.ac-icon.shape-drone svg,
.ac-icon.shape-balloon svg {
  width: 20px;
  height: 20px;
}
.ac-icon.ground svg {
  color: var(--bs-secondary);
}
.ac-icon.inside svg {
  color: var(--bs-danger);
}
.ac-icon.selected svg {
  color: var(--bs-warning);
  stroke: #000;
  width: 32px;
  height: 32px;
}
/* Aeronave elegida: un anillo que late alrededor, para encontrarla de un vistazo. */
.ac-icon {
  position: relative;
}
.ac-icon.selected::before {
  content: '';
  position: absolute;
  inset: -12px;
  border-radius: 50%;
  border: 3px solid var(--bs-warning);
  box-shadow: 0 0 0 2px rgba(0, 0, 0, 0.35);
  animation: ac-pulse 1.6s ease-out infinite;
  pointer-events: none;
}
@keyframes ac-pulse {
  from {
    transform: scale(0.6);
    opacity: 1;
  }
  to {
    transform: scale(1.5);
    opacity: 0;
  }
}
/* Al llegar desde una alerta: unos destellos más fuertes. */
.ac-icon.flash::after {
  content: '';
  position: absolute;
  inset: -6px;
  border-radius: 50%;
  background: rgba(255, 193, 7, 0.55);
  animation: ac-flash 0.7s ease-out 4;
  pointer-events: none;
}
@keyframes ac-flash {
  from {
    transform: scale(0.5);
    opacity: 1;
  }
  to {
    transform: scale(2.6);
    opacity: 0;
  }
}
@media (prefers-reduced-motion: reduce) {
  .ac-icon.selected::before {
    animation: none;
    transform: scale(1.1);
  }
  .ac-icon.flash::after {
    display: none;
  }
}
.leaflet-tooltip.ac-label.selected {
  background: var(--bs-warning);
  color: #000;
  font-size: 13px;
  padding: 1px 6px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.4);
}
.leaflet-tooltip.ac-label {
  background: rgba(255, 255, 255, 0.85);
  border: none;
  box-shadow: none;
  padding: 0 4px;
  font-size: 11px;
  font-weight: 600;
  color: var(--bs-dark);
}
.leaflet-tooltip.ac-label::before {
  display: none;
}
</style>
