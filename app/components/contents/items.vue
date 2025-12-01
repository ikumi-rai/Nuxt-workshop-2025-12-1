<template>
  <li>
    <NuxtLink :to="path">{{ title }}</NuxtLink>
  </li>
  <template v-if="children">
    <ul>
      <ContentsItems
        v-for="child in children"
        :key="child.title"
        :title="child.title"
        :path="child.path"
        :children="child.children"
      />
    </ul>
  </template>
</template>

<script setup lang="ts">
export interface Props {
  title: string
  path: string
  children?: Props[]
}

defineProps<Props>()
</script>
