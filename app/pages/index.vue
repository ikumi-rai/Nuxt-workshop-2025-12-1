<template>
  <Contents
    title="目次"
    :items="[
      {
        title: 'React 対 Vue',
        path: '/slides/01_react_vue'
      },
      {
        title: 'Vue 対 Nuxt',
        path: '/slides/02_vue_nuxt'
      },
      {
        title: 'Vueの書き方',
        path: '/slides/03_vue',
        children: [
          {
            title: 'Composition API',
            path: '/slides/03_vue/01_composition_api'
          },
          {
            title: 'Template',
            path: '/slides/03_vue/02_template'
          },
          {
            title: 'Script',
            path: '/slides/03_vue/03_script'
          },
          {
            title: 'Style',
            path: '/slides/03_vue/04_style'
          },
          {
            title: 'リアクティブシステム',
            path: '/slides/03_vue/05_reactive'
          }
        ]
      },
      {
        title: 'Nuxtの書き方',
        path: '/slides/04_nuxt',
        children: [
          {
            title: 'ディレクトリ構成',
            path: '/slides/04_nuxt/01_directory_structure'
          },
          {
            title: 'データフェッチ',
            path: '/slides/04_nuxt/02_data_fetching'
          }
        ]
      }
    ]"
  />
</template>
