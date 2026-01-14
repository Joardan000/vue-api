<template>
  <form>
    <input v-model="title" placeholder="Title" type="text">
    <input v-model="description" placeholder="Description" type="text">
    <select v-model="category">
      <option>electronics</option>
      <option>clothing</option>
      <option>books</option>
      <option>home</option>
      <option>other</option>
    </select>
    <select v-model="condition">
      <option>new</option>
      <option>used</option>
      <option>broken</option>
    </select>
    <button @click.prevent="handleSubmit" type="submit">submit</button>
  </form>
  <div class="max-w-[1200px] w-full mx-auto flex gap-5 flex-wrap">
    <div
        class="py-5 px-10 shadow rounded-xl shadow-xl w-full cursor-pointer transition transition-all transform transform-all duration-300 ease-out hover:scale-[1.02] hover:-translate-y-1 text-center justify-center gap-2 mx-auto hover:shadow-2xl"
        v-for="item in users" :key="item.id">
      <p>{{ item.id }}</p>
      <p class="my-2">{{ item.title }}</p>
      <p>{{ item.description }}</p>
      <button class="my-2 rounded-xl bg-red-500 text-white font-bold py-1 px-1" @click="deleteProduct(item.id)">
        delete
      </button>
      <button @click="editProduct(item.id)" class="my-2 rounded-xl bg-red-500 text-white font-bold py-1 px-1">
        edit
      </button>
    </div>
  </div>
</template>
<script setup>
import {onMounted, ref} from "vue";

let isPut = false

let isEditing = ref(false)
let editingId = ref(null)

let title = ref('')
let description = ref('')
let category = ref('')
let condition = ref('')
let users = ref([]);

async function handleSubmit(event) {
  event.preventDefault()

  if (isEditing.value) {
    await updateProduct()
  } else {
    await postData()
  }
}

async function updateProduct() {
  try {
    let res = await fetch(`https://effective-mobile.duckdns.org/api/ads/${editingId.value}/`, {
      method: 'PUT',
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        title: title.value,
        description: description.value,
        category: category.value,
        condition: condition.value,
      })
    })
    if (res.ok) {
      title.value = ''
      description.value = ''
      category.value = ''
      condition.value = ''
      isEditing.value = false
      editingId.value = null
      await getData()
    }
  } catch (error) {
    console.log(error)
  }
}

async function getData() {
  try {
    let res = await fetch("https://effective-mobile.duckdns.org/api/ads/");
    let data = await res.json();
    users.value = data.results;

    console.log(data.results)
  } catch (error) {
    console.log(error)
  }
}

async function postData() {
  try {
    let res = await fetch('https://effective-mobile.duckdns.org/api/ads/', {
      method: 'POST',
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        title: title.value,
        description: description.value,
        category: category.value,
        condition: condition.value,
      })
    })
    if (res.ok) {
      title.value = ''
      description.value = ''
      category.value = ''
      condition.value = ''
      await getData()
    }
  } catch (error) {
    console.log(error)
  }
}

onMounted(() => {
  getData()
});

async function deleteProduct(id) {
  try {
    let res = await fetch(`https://effective-mobile.duckdns.org/api/ads/${id}/`, {method: "DELETE"});
    if (res.ok) {
      await getData()
      console.log("Successfully deleted")
    }
  } catch (err) {
    console.log(err)
  }
}

async function editProduct(id) {
  try {
    let res = await fetch(`https://effective-mobile.duckdns.org/api/ads/${id}/`)
    let data = await res.json();

    title.value = data.title;
    description.value = data.description;
    category.value = data.category;
    condition.value = data.condition;

    isEditing.value = true
    editingId.value = id
  } catch (error) {
    console.log(error)
  }
}
</script>