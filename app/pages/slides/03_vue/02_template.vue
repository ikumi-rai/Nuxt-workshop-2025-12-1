<template>
  <h2> Template </h2>
  <div>
    <code>{{ template }}</code>
    <p>
      通常のHTMLに加えてVue独自のディレクティブを書くことができる <br/>
      v-bind と v-on に省略記法があるので注意 <br/>
    </p>
    <p>
      参考: <a href="https://ja.vuejs.org/api/built-in-directives.html" target="_blank"> ビルトインのディレクティブ </a>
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
<\/template>`
</script>

<style lang="scss" scoped>
div {
  margin: 0px 24px;
}
p {
  white-space: pre-line;
}
</style>
