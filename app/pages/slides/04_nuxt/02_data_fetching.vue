<template>
  <h2> データフェッチ </h2>
  <div>
    <p>
      SSRについて誤解されがちだが <br/>
      サーバーサイドでレンダリングされたページもクライアントサイドでもう一度レンダリングされている <br/>
      Nuxtにおいてはコンポーネントに書かれたコードがサーバーとクライアントの両方で実行される <br/>
      つまり以下のようなコードはサーバーとクライアントで二度データ取得を行うことになる <br/>
    </p>
    <code>{{ fetchTwiceCode }}</code>
    <img :src="catTwice?.[0]?.url" />
    <p>
      これを防ぐための構文が useAsyncData() である<br/>
      参考: <a href="https://ja.vuejs.org/api/built-in-directives.html" target="_blank"> $fetch </a> <br/>
    </p>
    <code>{{ fetchOnceCode }}</code>
    <img :src="catOnce.data.value?.[0]?.url" />
    <p>
      なお useFetch() という useAsyncData() + $fetch のラッパーもあるが、推奨しない <br/>
      参考: <a href="https://zenn.dev/mikinovation/articles/20221226-nuxt3-use-fetch-async-data" target="_blank"> Nuxt3で個人的にuseFetchよりuseAsyncDataを推したい理由 </a> <br/>
    </p>
  </div>
</template>

<script setup lang="ts">
const _URL = "https://api.thecatapi.com/v1/images/search"
const catTwice = await $fetch<{url: string}[]>(_URL)
const catOnce = await useAsyncData<{url: string}[]>(
  "cat",
  () => $fetch(_URL)
)

const fetchTwiceCode =
`<script setup lang="ts">
const _URL = "https://api.thecatapi.com/v1/images/search"
const catTwice = await $fetch<{url: string}[]>(_URL)
<\/script>`

const fetchOnceCode =
`<script setup lang="ts">
const _URL = "https://api.thecatapi.com/v1/images/search"
const catOnce = await useAsyncData<{url: string}[]>(
  "cat",
  () => $fetch(_URL)
)
<\/script>`
</script>

<style lang="scss" scoped>
div {
  margin: 0px 24px;
}

img {
  display: block;
  margin: 0 auto;
}
</style>
