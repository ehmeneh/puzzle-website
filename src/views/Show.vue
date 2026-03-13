<template>
  <div class="show-word">
    <section class="word-info">
      <h1 class="bubble-title">Word Details</h1>

      <!-- Spanish Input Box -->
      <div class="content-box">
        <div class="ui labeled input fluid">
          <div class="ui label">
            <i class="spain flag"></i> Spanish
          </div>
          <input type="text" readonly :value="word.spanish" class="word-input" />
        </div>
      </div>

      <!-- English Input Box -->
      <div class="content-box">
        <div class="ui labeled input fluid">
          <div class="ui label">
            <i class="united kingdom flag"></i> English
          </div>
          <input type="text" readonly :value="word.english" class="word-input" />
        </div>
      </div>

      <!-- German Input Box -->
      <div class="content-box">
        <div class="ui labeled input fluid">
          <div class="ui label">
            <i class="germany flag"></i> German
          </div>
          <input type="text" readonly :value="word.german" class="word-input" />
        </div>
      </div>

      <!-- Edit + Back Buttons -->
      <div class="actions">
        <router-link :to="{ name: 'edit', params: { id: this.$route.params.id }}" class="btn-action">
          <i class="fas fa-edit"></i> Edit Word
        </router-link>

        <router-link :to="{ name: 'words' }" class="btn-action">
          <i class="fas fa-arrow-left"></i> Back to List
        </router-link>
      </div>
    </section>
  </div>
</template>

<script>
import { api } from '../helpers/helpers';

export default {
  name: 'show',
  data() {
    return {
      word: ''
    };
  },
  async mounted() {
    this.word = await api.getWord(this.$route.params.id);
  },
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');

.show-word {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100%;
  padding: 3rem 1rem;
  background-color: #f8efff;
  font-family: 'Poppins', sans-serif;
  animation: fadeIn 1s ease;
}

.word-info {
  text-align: center;
  background-color: #e5d1f2;
  padding: 3rem;
  border-radius: 1.5rem;
  box-shadow: 0 10px 20px rgba(128, 0, 128, 0.1);
  width: 100%;
  max-width: 600px;
}

.bubble-title {
  display: inline-block;
  background-color: #d1c4e9;
  color: #4a148c;
  padding: 1rem 2rem;
  border-radius: 3rem;
  box-shadow: 0 5px 15px rgba(80, 0, 120, 0.2);
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 2rem;
  animation: floatIn 0.8s ease-out;
  letter-spacing: 1px;
}

/* Content Box Styling */
.content-box {
  background-color: #fff;
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  border-radius: 1rem;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.ui.input input {
  font-size: 1.2rem;
  font-weight: 400;
  color: #4a148c;
  text-align: center;
  background-color: #fff;
  border-radius: 0.5rem;
  padding: 1rem;
  width: 100%;
}

.ui.input input:readonly {
  background-color: #f3e5f5;
}

.actions {
  margin-top: 2rem;
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

.btn-action {
  padding: 1rem 2rem;
  background-color: #ba68c8;
  color: white;
  border-radius: 0.75rem;
  text-decoration: none;
  font-weight: 600;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  transition: background-color 0.3s ease, transform 0.3s ease;
}

.btn-action:hover {
  background-color: #ab47bc;
  transform: scale(1.05);
}

.btn-action i {
  margin-right: 0.5rem;
}

/* Fade In + Bubble Float Animation */
@keyframes fadeIn {
  0% {
    opacity: 0;
    transform: translateY(20px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes floatIn {
  0% {
    transform: scale(0.8) translateY(-20px);
    opacity: 0;
  }
  100% {
    transform: scale(1) translateY(0);
    opacity: 1;
  }
}
</style>
