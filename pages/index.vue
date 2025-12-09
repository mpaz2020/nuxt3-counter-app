<script lang="ts">
export default {
  layout: "default",
};
</script>

<script setup lang="ts">
// const { data } = await useAsyncData("searchData", () =>
//   $fetch("/api/hello?search=masha")
// );
import { ref } from "vue";
const searchText = ref("");
const myData = ref([]) as any;
async function searchForStuff() {
  const data = await fetch(`/api/hello?search=${searchText.value}`);
  const json = await data.json();
  console.log(json);
  myData.value = json;
}
</script>

<template>
  <h1>Index Page</h1>
  <div>
    <form class="form" @submit.prevent="searchForStuff">
      <input type="text" v-model="searchText" />
      <button>Search For TV Shows</button>
    </form>
    <div class="stuff">
      <div v-for="show in myData" :key="show">
        <img :src="show.show?.image?.medium" alt="" srcset="" />
      </div>
    </div>
  </div>
</template>

<style>
.stuff {
  margin-top: 50px;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
}
</style>
