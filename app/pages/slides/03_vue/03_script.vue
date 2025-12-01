<template>
  <h2> Script </h2>
  <div>
    <code>{{ template }}</code>
    scriptには現在でも使用できる古い記法がいくつか存在する
    <code>{{ oldScript }}</code>
    が、基本的には ↓ を使用するべき(TSフレンドリーなため)
    <code>{{ newScript }}</code>
    <p>
      参考: <a href="https://ja.vuejs.org/api/sfc-script-setup.html" target="_blank"> script setup </a>
    </p>
  </div>
</template>

<script setup lang="ts">
const template =
`<script setup lang="ts">
  template = \`...\`
<\/script>`

const oldScript = 
`<script lang="ts">
export default {
  props: {
    title: String
  },
  setup(props) {
    const ret = doSomething(props.title)
    return { ret }
  }
}
<\/script>`

const newScript =
`<script setup lang="ts">
interface Props {
  title: string
}
const _props = defineProps<Props>()
const ret = doSomething(_props.title)
<\/script>`
</script>

<style lang="scss" scoped>
div {
  margin: 0px 24px;
}
</style>
