<script setup>
defineProps({
  course: Object
})
import { ref } from "vue"
const emit = defineEmits(["add"])

const added = ref(false)

function clicked() {
  added.value = !added.value 

  if (added.value) {
    emit("add")      
  } else {
    emit("remove") 
  }
}


const enrolled = ref(false)

function enroll() {
  enrolled.value = !enrolled.value
}
</script>

<template>
<div class="course_card">
    <img :src="course.image">
    <h2>{{ course.title }}</h2>
    <p>{{ course.description }}</p>
    <h4>Chef level: {{ course.level }} </h4>
    <h4>Duration: {{ course.duration }}</h4>
    <h3>R{{ course.price }}</h3>
    <div>
        <button
         @click="clicked" 
         id="wishlist"
        >
        {{ added ? "Added" : "Add to wishlist" }}
        </button>
        <button
        id="enroll"
        @click="enroll"
        >
        {{ enrolled ? "Enrolled" : "Enroll" }}
      </button>
    </div>
</div>

</template>

<style scoped>
.course_card{text-align: center;
    background-color: #111111;
    color: white;
    margin-top: 50px;
    margin-left: 80px;
    width: 300px;
    border-radius: 8px;
    padding: 15px
}

button{background-color: #666666;
    color: #7d0303;
    padding: 10px;
    margin: 10px;
    border: none;
    border-radius: 5px;
}

#wishlist:hover{
    background-color: #000000;
    color: #cf0000;
}

#enroll:hover{background-color: #d5d5d5;
    color: #c10000
}

img{height: 200px;
    width: 200px;    
}

#enroll:disabled {
  background-color: gray;
  color: white;}
</style>