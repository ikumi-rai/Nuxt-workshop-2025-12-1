<template>
  <h2> Composition API </h2>
  <div>
    <code>{{ template }}</code>
    script → template → style の順で書くのが公式の推奨
    <p>
      参考: <a href="https://ja.vuejs.org/style-guide/rules-recommended.html#single-file-component-top-level-element-order" target="_blank"> 単一ファイルコンポーネントのトップレベル要素の順序 </a>
    </p>
  </div>
</template>

<script setup lang="ts">
const template =
`<template>
  <h2> Composition API </h2>
  <div>
    <code>{{ template }}</code>
  </div>
<\/template>

<script setup lang="ts">
  template = \`...\`
<\/script>

<style lang="scss" scoped>
pre {
  margin-left: 24px;
}
<\/style>`
</script>

<style lang="scss" scoped>
div {
  margin: 0px 24px;
}
</style>
