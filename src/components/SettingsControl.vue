<script setup>
import { onMounted, ref, watch } from 'vue'

const open = ref(false)
const darkMode = ref(true)

onMounted(() => {
  const saved = localStorage.getItem('kj-portfolio-theme')
  darkMode.value = saved ? saved === 'dark' : true
  applyTheme()
})

watch(darkMode, () => {
  applyTheme()
  localStorage.setItem('kj-portfolio-theme', darkMode.value ? 'dark' : 'light')
})

function applyTheme() {
  document.documentElement.dataset.theme = darkMode.value ? 'dark' : 'light'
}
</script>

<template>
  <div class="settings-control">
    <button class="settings-trigger" type="button" aria-label="Settings" title="Settings" :aria-expanded="open" aria-controls="site-settings" @click="open = !open">
      <i class="mdi mdi-cog-outline" aria-hidden="true"></i>
    </button>
    <section v-if="open" id="site-settings" class="settings-popover" aria-label="Website settings">
      <div class="settings-heading"><button class="settings-close" type="button" aria-label="Close settings" @click="open = false">×</button></div>
      <label class="theme-setting">
        <span class="theme-icon"><i class="mdi" :class="darkMode ? 'mdi-weather-night' : 'mdi-white-balance-sunny'" aria-hidden="true"></i></span>
        <span class="theme-copy"><strong>Dark mode</strong><small>{{ darkMode ? 'On · easy on the eyes' : 'Off · light appearance' }}</small></span>
        <input v-model="darkMode" type="checkbox" role="switch" aria-label="Toggle dark mode" />
        <span class="theme-switch" aria-hidden="true"></span>
      </label>
    </section>
  </div>
</template>

<style scoped>
.settings-control { position: fixed; z-index: 100; right: 22px; bottom: 22px; display: grid; justify-items: end; gap: 10px; font-family: 'DM Sans', sans-serif; }
.settings-trigger { display: inline-flex; width: 44px; min-height: 44px; align-items: center; justify-content: center; padding: 0; border: 1px solid var(--border-strong); border-radius: 99px; color: var(--ink); background: var(--bg-elevated); box-shadow: var(--glass-shadow); cursor: pointer; -webkit-backdrop-filter: blur(16px); backdrop-filter: blur(16px); transition: transform .2s ease, border-color .2s ease, box-shadow .2s ease; }
.settings-trigger:hover { transform: translateY(-2px); border-color: var(--accent); }
.settings-trigger i { font-size: 19px; }
.settings-popover { width: min(310px, calc(100vw - 32px)); padding: 18px; border: 1px solid var(--border-strong); border-radius: 16px; color: var(--ink); background: var(--menu-bg); box-shadow: var(--glass-shadow); -webkit-backdrop-filter: blur(22px); backdrop-filter: blur(22px); animation: settings-pop-in .2s ease-out both; }
.settings-heading { display: flex; justify-content: flex-end; margin-bottom: 12px; }
.settings-close { width: 28px; height: 28px; border: 1px solid var(--border); border-radius: 50%; color: var(--ink); background: transparent; font-size: 17px; cursor: pointer; }
.theme-setting { position: relative; display: flex; min-height: 58px; align-items: center; gap: 12px; padding: 10px 12px; border: 1px solid var(--border); border-radius: 12px; background: var(--surface-charcoal); cursor: pointer; }
.theme-icon { display: grid; width: 34px; height: 34px; flex: 0 0 34px; place-items: center; border-radius: 9px; color: var(--accent); background: rgb(143 82 155 / 14%); font-size: 18px; }
.theme-copy { display: grid; flex: 1; gap: 3px; }
.theme-copy strong { color: var(--ink); font-size: 13px; font-weight: 600; }
.theme-copy small { color: var(--muted); font-size: 11px; }
.theme-setting input { position: absolute; right: 12px; width: 38px; height: 22px; margin: 0; opacity: 0; cursor: pointer; }
.theme-switch { position: relative; width: 36px; height: 20px; flex: 0 0 36px; border: 1px solid var(--border-strong); border-radius: 99px; background: var(--bg-panel); transition: background .2s; }
.theme-switch::after { position: absolute; top: 2px; left: 2px; width: 14px; height: 14px; border-radius: 50%; content: ''; background: var(--muted); transition: transform .2s, background .2s; }
.theme-setting input:checked + .theme-switch { background: var(--accent-strong); border-color: var(--accent); }
.theme-setting input:checked + .theme-switch::after { transform: translateX(16px); background: #fff; }
.theme-setting input:focus-visible + .theme-switch { outline: 2px solid var(--accent); outline-offset: 3px; }
@keyframes settings-pop-in { from { opacity: 0; transform: translateY(8px) scale(.98); } to { opacity: 1; transform: translateY(0) scale(1); } }
@media (prefers-reduced-motion: reduce) { .settings-popover { animation: none; } }
@media (max-width: 480px) { .settings-control { right: 14px; bottom: 14px; }.settings-trigger { width: 42px; min-height: 42px; } }
</style>
