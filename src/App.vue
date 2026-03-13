<template>
  <div class="app">
    <header>
      <h1>Менеджер книг</h1>
    </header>
    <main>
      <AddBookForm @add-book="addBook" />
      <BookFilters
        v-model:searchQuery="searchQuery"
        v-model:filter="currentFilter"
        :books="books"
      />
      
      <div v-if="filteredBooks.length === 0" class="empty-state">
        <p>Книги не найдены</p>
        <p>Добавьте первую книгу или измените параметры поиска</p>
      </div>
      
      <div v-else class="books-list">
        <BookCard
          v-for="book in filteredBooks"
          :key="book.id"
          :book="book"
          @toggle="toggleBook(book.id)"
          @delete="deleteBook(book.id)"
          @rate="rateBook(book.id, $event)"
          @toggle-favorite="toggleFavorite(book.id)"
        />
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import AddBookForm from './components/AddBookForm.vue'
import BookFilters from './components/BookFilters.vue'
import BookCard from './components/BookCard.vue'

const books = ref([])
const savedBooks = localStorage.getItem('books')

if (savedBooks) {
  books.value = JSON.parse(savedBooks).map(b => ({
    ...b,
    isFavorite: b.isFavorite || false 
  }))
}

const currentFilter = ref('all')
const searchQuery = ref('')

watch(books, (newBooks) => {
  localStorage.setItem('books', JSON.stringify(newBooks))
}, { deep: true })

const addBook = (bookData) => {
  const newBook = {
    id: Date.now(),
    ...bookData,
    completed: false,
    rating: 0,
    isFavorite: false
  }
  books.value.push(newBook)
}

const toggleBook = (id) => {
  const book = books.value.find(b => b.id === id)
  if (book) {
    book.completed = !book.completed
    if (!book.completed) book.rating = 0
  }
}

const toggleFavorite = (id) => {
  const book = books.value.find(b => b.id === id)
  if (book) book.isFavorite = !book.isFavorite
}

const rateBook = (id, rating) => {
  const book = books.value.find(b => b.id === id)
  if (book && book.completed) book.rating = rating
}

const deleteBook = (id) => {
  if (confirm('Удалить книгу?')) {
    books.value = books.value.filter(b => b.id !== id)
  }
}

const filteredBooks = computed(() => {
  return books.value
    .filter(book => {
      if (currentFilter.value === 'unread') return !book.completed
      if (currentFilter.value === 'read') return book.completed
      if (currentFilter.value === 'favorites') return book.isFavorite
      return true
    })
    .filter(book => {
      if (!searchQuery.value) return true
      const query = searchQuery.value.toLowerCase()
      return book.title.toLowerCase().includes(query) ||
             book.author.toLowerCase().includes(query)
    })
})
</script>