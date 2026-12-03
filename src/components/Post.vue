<script setup lang="ts">
defineProps(['title', 'image'])
</script>

<style scoped>
  div{
    border: 1px solid #CCC;
    padding: 10px;
    margin: 10px;
}
image{
    width: 100px;
    height: 100px;
}

</style>
<template>
    <div>
        <img :src="image" :alt="title" />
        <div>{{ title }}</div>
    </div>
</template>
