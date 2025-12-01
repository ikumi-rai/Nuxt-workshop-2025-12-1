<template>
  <header>
    Nuxt脳を作ろう 2025/12/1
  </header>
  <main>
    <slot />
  </main>
  <footer>
    <NuxtLink :to="link.prev"> < prev </NuxtLink>
    <NuxtLink to="/"> top </NuxtLink>
    <NuxtLink :to="link.next"> next > </NuxtLink>
  </footer>
</template>

<script setup lang="ts">
const _ORDER = [
  "/",
  "/slides/01_react_vue",
  "/slides/02_vue_nuxt",
  "/slides/03_vue",
  "/slides/03_vue/01_composition_api",
  "/slides/03_vue/02_template",
  "/slides/03_vue/03_script",
  "/slides/03_vue/04_style",
  "/slides/03_vue/05_reactive",
  "/slides/04_nuxt",
  "/slides/04_nuxt/01_directory_structure",
  "/slides/04_nuxt/02_data_fetching",
]

const _route = useRoute()

const link = computed(() => {
  const index = _ORDER.indexOf(_route.path)
  return {
    prev: _ORDER.at(index - 1),
    next: _ORDER.at(index + 1 - _ORDER.length),
  }
})
</script>


<style lang="scss">
body {
  margin: 0px;
  padding: 0px;
}

code {
  display: block;
  margin: 12px 0px;
  padding: 12px;
  border-radius: 4px;
  background-color: #F0F0F0;
  white-space: pre-wrap;
}

table {
  border-collapse: collapse;

  th {
    background-color: #F0F0F0;
  }

  th, td {
    border: 1px solid #CCC;
    padding: 8px;
    text-align: center;
  }
}
</style>

<style lang="scss" scoped>
header {
  position: fixed;
  top: 0;
  width: calc(100% - 48px);
  padding: 24px;

  text-align: right;
}

main {
  position: fixed;
  inset: 0;
  margin: 128px;
  border: 1px solid #CCC;
  padding: 24px 36px 48px;
  overflow: auto;
}

footer {
  position: fixed;
  bottom: 0;
  width: calc(100% - 48px);
  padding: 24px;

  display: flex;
  justify-content: space-between;
}
</style>
