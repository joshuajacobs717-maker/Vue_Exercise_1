<script setup>
defineProps({
    wish: Number
})
</script>


<template>
    <div id="header">
        <img id="logo" src="https://i.postimg.cc/sXd4RLGg/logo.png">
        <h4 id="wish_count">Wish listed: {{ wish }}</h4>
    </div>
</template>


<style scoped>
#header{
    background-color: #6d0000;
    padding: 10px;
    
}

#wish_count{
    background-color: #000000;
    color: #ffffff;
    margin-left: 90%;
    border-radius: 5px;
    padding: 5px;
    
}

#logo{
    height: 80px;
    width: 80px;
}
</style>