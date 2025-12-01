<template>
  <h2> {{ title }} </h2>
  <ul>
    <ContentsItems
      v-for="item in items"
      :key="item.title"
      :title="item.title"
      :path="item.path"
      :children="item.children"
    />
  </ul>
</template>

<script setup lang="ts">
import type { Props as Items } from './items.vue'

interface Props {
  title: string
  items: Items[]
}

defineProps<Props>()
</script>
