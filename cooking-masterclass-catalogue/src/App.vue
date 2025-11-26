<script setup>
    import Cards from './components/Cards.vue'
    import { courses } from './data/courses.js'
    import Header from './components/Header.vue'
    import { ref } from "vue"
    const count = ref(0)

    function increase() {
    count.value++
}

    function decrease() {
    count.value--
    }
</script>

<template>
<div id="app_container">
  <div>
    <Header
    :wish="count"
    />
  </div>
  <div id="layout">
    <Cards
  v-for="course in courses"
    :key="course.id"
    :course="course"
    @add="increase"
    @remove="decrease"
   />
  </div>
</div>

  
</template> 

<style scoped>
  #layout{display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  }

  #app_container{
    background-color: #000000;
  }
</style>
