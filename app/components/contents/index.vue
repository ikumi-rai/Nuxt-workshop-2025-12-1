<template>
  <h2> {{ title }} </h2>
  <ul>
    <ContentsItem
      v-for="item in items"
      :key="item.title"
      :title="item.title"
      :path="item.path"
      :children="item.children"
    />
  </ul>
</template>

<script setup lang="ts">
import type { Props as Item } from './item.vue'

interface Props {
  title: string
  items: Item[]
}

defineProps<Props>()
</script>
