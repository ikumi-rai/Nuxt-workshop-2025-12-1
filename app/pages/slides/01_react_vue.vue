<template>
  <h2> React 対 Vue </h2>
  <table>
    <thead>
      <tr>
        <th scope="col">React</th>
        <th scope="col">Vue</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td> JSでUIを宣言する </td>
        <td> HTMLでUIを宣言する </td>
      </tr>
      <tr>
        <td> 表示とロジックを分離する </td>
        <td> 表示と表示に関するロジックを <br/> 1ファイルにまとめる </td>
      </tr>
      <tr>
        <td> 再レンダリングしない部分をマークする </td>
        <td> 再レンダリングする部分をマークする </td>
      </tr>
    </tbody>
  </table>
</template>

<style lang="scss" scoped>
table {
  margin: 0 auto;
  width: 90%;
}
</style>
