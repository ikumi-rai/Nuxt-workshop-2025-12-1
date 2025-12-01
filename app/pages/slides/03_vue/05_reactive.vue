<template>
  <h2> リアクティブシステム </h2>
  <div>
    <p>
      <button @click="count++"> クリック！ </button> <br/>
      count*1: {{ count }} <br/>
      count*2: {{ double }} <br/>
      count*3: {{ triple }} <br/>
    </p>
    <code>{{ template }}</code>
    <p>
      参考: <a href="https://ja.vuejs.org/guide/essentials/reactivity-fundamentals.html" target="_blank"> リアクティビティーの基礎 </a> <br/>
      参考: <a href="https://ja.vuejs.org/guide/essentials/computed.html" target="_blank"> 算出プロパティ </a> <br/>
    </p>
  </div>
</template>

<script setup lang="ts">
const template =
`<template>
  ...
    <button @click="count++"> クリック！ </button>
    count*1: {{ count }}
    count*2: {{ double }}
    count*3: {{ triple }}
  ...
<\/template>

<script setup lang="ts">
const count = ref(0)
const double = computed(() => count.value * 2)
const triple = count.value * 3
<\/script>`

const count = ref(0)
const double = computed(() => count.value * 2)
const triple = count.value * 3
</script>

<style lang="scss" scoped>
div {
  margin: 0px 24px;
}
</style>
