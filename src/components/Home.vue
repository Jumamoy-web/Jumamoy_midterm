<!-- src/views/Home.vue -->
<template>
  <div class="container py-5">

    <h1 clas="mb-4 texp-secondary">THIS IS MY LANDING PAGE</h1>
    <h3 class="mb-4 text-primary">BOOK SEARCH</h3>


    <!-- Form -->
    <form @submit.prevent="searchBooks" novalidate>
      <div class="mb-3">
        <label for="title" class="form-label">Book Title</label>
        <input
          type="text"
          id="title"
          class="form-control"
          v-model="title"
          :class="{ 'is-invalid': titleError }"
        />
        <div class="invalid-feedback" v-if="titleError">{{ titleError }}</div>
      </div>

      <div class="mb-3">
        <label for="author" class="form-label">Author</label>
        <input
          type="text"
          id="author"
          class="form-control"
          v-model="author"
          :class="{ 'is-invalid': authorError }"
        />
        <div class="invalid-feedback" v-if="authorError">{{ authorError }}</div>
      </div>

      <button class="btn btn-primary" type="submit">Search</button>
    </form>

    <!-- Loading -->
    <div v-if="loading" class="mt-4">
      <div class="spinner-border text-info" role="status">
        <span class="visually-hidden">Loading...</span>
      </div>
    </div>

    <!-- Error -->
    <div v-if="error" class="alert alert-danger mt-4">{{ error }}</div>

    <!-- Results -->
    <div v-if="books.length > 0" class="mt-4">
      <h4>Results:</h4>
      <ul class="list-group">
        <li v-for="book in books" :key="book.key" class="list-group-item">
          <strong>{{ book.title }}</strong><br />
          <small>by {{ book.author_name?.join(', ') || 'Unknown' }}</small>
        </li>
      </ul>
    </div>

    <div v-else-if="searched && !loading" class="mt-4 alert alert-warning">
      No books found.
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const title = ref('')
const author = ref('')
const titleError = ref('')
const authorError = ref('')
const books = ref([])
const error = ref('')
const loading = ref(false)
const searched = ref(false)

function validateForm() {
  titleError.value = ''
  authorError.value = ''
  let valid = true

  if (!title.value.trim()) {
    titleError.value = 'Title is required.'
    valid = false
  }

  if (!author.value.trim()) {
    authorError.value = 'Author is required.'
    valid = false
  }
  if(author.value == "Karl"){
  authorError.value = 'Walay Author na bayot'
   valid = false
  }

  return valid
}

async function searchBooks() {
  if (!validateForm()) return

  loading.value = true
  books.value = []
  error.value = ''
  searched.value = false

  const query = `https://openlibrary.org/search.json?title=${encodeURIComponent(
    title.value
  )}&author=${encodeURIComponent(author.value)}`

  try {
    const res = await fetch(query)
    const data = await res.json()

    if (data.docs && data.docs.length > 0) {
      books.value = data.docs.slice(0, 10)
    } else {
      books.value = []
    }

    searched.value = true
  } catch (err) {
    error.value = 'Failed to fetch books. Please try again later.'
  } finally {
    loading.value = false
  }
}
</script>
