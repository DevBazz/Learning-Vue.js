<script setup>
 import {ref, computed} from "vue"

 const header = ref('Shoping List App')
 const newItem = ref("")
 const newItemPriority = ref("low")
const characterCount = computed(() => {
  if (newItem.value.length <= 100){
    return newItem.value.length
  }
})

const reversedItems = computed(() => {
  return [...items.value].reverse()
})

 const items = ref([
 {id: 1, label: "10 Party Hats"},
 {id: 2, label: "2 Board Games"},
 {id: 3, label: "20 Cups of Teas"}
 ])


 const addNewItem = () => {
  items.value = [...items.value, {id: items.value.length + 1, label: newItem.value}]
  
  newItem.value = ""
 }
</script>

<template>
<div class="wrapper">
 <h1>{{ header }}</h1>
 <form 
  @submit.prevent="addNewItem"
 class="input-wrapper">
 <input type="text" placeholder="Add New Item" v-model.trim="newItem"/>
 <button  class="btn">Add Item</button>
 Priority:
 <label>
 <input type="radio" v-model="newItemPriority" value="high"/>
 High
</label>

 <label>
 <input type="radio" v-model="newItemPriority" value="low"/>
 Low
</label>
</form>
 <p>{{characterCount}}/100</p>
 <h2>{{newItem}}</h2>
 <ul>
 <li v-for="({id, label}, index) in reversedItems" :key="id">{{index + 1}} {{label}}</li>
</ul>
</div>
</template>

<style scoped>
  .wrapper{
    width:50vw;
    height:50vh;
    box-shadow:0 0 5px 5px #000000;
    margin: 0 auto;
    margin-top:60px;
    display:flex;
    flex-direction:column;
    justify-content: center;
    align-items:center;
  }

  input {
    padding:5px;
  }

  .btn{
    padding:7px;
    border-radius:10px;
    margin-left:5px;
  }
</style>