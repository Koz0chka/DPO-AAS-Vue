<template>
  <div class="book-card" :class="{ completed: book.completed, favorite: book.isFavorite }">
    <div class="book-info">
      <h3>
        {{ book.title }}
        <span 
          class="favorite-icon" 
          @click.stop="$emit('toggle-favorite')"
          :title="book.isFavorite ? 'Убрать из избранного' : 'Добавить в избранное'"
        >
          {{ book.isFavorite ? '❤️' : '🤍' }}
        </span>
      </h3>
      <p class="author">{{ book.author }}</p>
      <span class="genre-badge">{{ book.genre }}</span>
    </div>
    
    <div class="book-actions">
      <div v-if="book.completed" class="rating">
        <span 
          v-for="star in 5" 
          :key="star" 
          class="star"
          :class="{ filled: star <= book.rating }"
          @click="$emit('rate', star)"
        >
          ★
        </span>
      </div>

      <div class="buttons">
        <button @click="$emit('toggle')" class="btn-toggle">
          {{ book.completed ? '✓ Прочитано' : 'Отметить' }}
        </button>
        <button @click="$emit('delete')" class="btn-delete">✕</button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  book: {
    type: Object,
    required: true
  }
});

defineEmits(['toggle', 'delete', 'rate', 'toggle-favorite']);
</script>

<style scoped>
.book-card {
  background: white;
  padding: 15px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
  margin-bottom: 10px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: all 0.3s;
  border-left: 5px solid transparent;
}

.book-card.completed {
  background: #f9f9f9;
  border-left-color: #4CAF50;
  opacity: 0.9;
}

.book-card.favorite {
  background-color: #fff9f9;
  border-left-color: #ff5252;
}

.book-info h3 {
  margin: 0 0 5px;
  font-size: 1.1em;
  display: flex;
  align-items: center;
  gap: 8px;
}

.author {
  margin: 0;
  color: #666;
  font-size: 0.9em;
}

.genre-badge {
  display: inline-block;
  margin-top: 5px;
  font-size: 0.75em;
  background: #eee;
  padding: 2px 8px;
  border-radius: 10px;
  color: #555;
}

.favorite-icon {
  cursor: pointer;
  font-size: 1em;
  transition: transform 0.2s;
}

.favorite-icon:hover {
  transform: scale(1.2);
}

.rating {
  margin-bottom: 5px;
  text-align: right;
}

.star {
  cursor: pointer;
  font-size: 1.2em;
  color: #ddd;
  transition: color 0.2s;
}

.star.filled {
  color: #ffc107;
}

.buttons {
  display: flex;
  gap: 5px;
}

button {
  border: none;
  padding: 5px 10px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9em;
}

.btn-toggle {
  background: #e8e8e8;
}

.btn-toggle:hover {
  background: #d4d4d4;
}

.btn-delete {
  background: transparent;
  color: #ff4444;
}

.btn-delete:hover {
  background: #ffebee;
}
</style>