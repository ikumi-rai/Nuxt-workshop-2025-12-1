<template>
  <h2> Style </h2>
  <div>
    <code>{{ template }}</code>
    scoped VS module
    <table>
      <thead>
        <tr>
          <th scope="col">scoped</th>
          <th scope="col">module</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td> classが被らないようにする目的 </td>
          <td> classが被らないようにする目的 </td>
        </tr>
        <tr>
          <td> 名前衝突の可能性は僅かにある </td>
          <td> 名前衝突の可能性は完全にない </td>
        </tr>
        <tr>
          <td> グローバルCSSが扱いやすい </td>
          <td> グローバルCSSが扱いにくい </td>
        </tr>
      </tbody>
    </table>
    個人的なおすすめは scoped
    <p>
      参考: <a href="https://ja.vuejs.org/api/sfc-css-features.html" target="_blank"> SFC CSS 機能 </a>
    </p>
  </div>
</template>

<script setup lang="ts">
const template =
`<style lang="scss" scoped>
pre {
  margin-left: 24px;
}
<\/style>`
</script>

<style lang="scss" scoped>
div {
  margin: 0px 24px;
}

table {
  margin: 12px;
}
</style>
