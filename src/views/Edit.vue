<template>
  <div class="edit-word">
    <section class="edit-form-container">
      <h1 class="bubble-title">{{ isEdit ? 'Edit Word' : 'Add New Word' }}</h1>

      <!-- Spanish -->
      <div class="content-box">
        <div class="ui labeled input fluid">
          <div class="ui label">
            <i class="spain flag"></i> Spanish
          </div>
          <input
            type="text"
            v-model="word.spanish"
            placeholder="Enter Spanish word"
            class="word-input"
          />
        </div>
      </div>

      <!-- English -->
      <div class="content-box">
        <div class="ui labeled input fluid">
          <div class="ui label">
            <i class="united kingdom flag"></i> English
          </div>
          <input
            type="text"
            v-model="word.english"
            placeholder="Enter English word"
            class="word-input"
          />
        </div>
      </div>

      <!-- German -->
      <div class="content-box">
        <div class="ui labeled input fluid">
          <div class="ui label">
            <i class="germany flag"></i> German
          </div>
          <input
            type="text"
            v-model="word.german"
            placeholder="Enter German word"
            class="word-input"
          />
        </div>
      </div>

      <!-- Action Buttons -->
      <div class="actions">
        <button @click="createOrUpdate" class="btn-action">
          <i class="fas fa-save"></i> Save Word
        </button>
        <router-link to="/words" class="btn-action">
          <i class="fas fa-arrow-left"></i> Back to List
        </router-link>
      </div>
    </section>
  </div>
</template>

<script>
import { api } from '../helpers/helpers';

export default {
  name: 'EditWord',
  data() {
    return {
      word: {
        spanish: '',
        english: '',
        german: ''
      },
      isEdit: false
    };
  },
  async mounted() {
    const id = this.$route.params.id;
    if (id) {
      this.isEdit = true;
      this.word = await api.getWord(id);
    }
  },
  methods: {
    async createOrUpdate() {
      if (this.isEdit) {
        await api.updateWord(this.word);
        this.flash('Word updated!', 'success');
        this.$router.push(`/words/${this.word._id}`);
      } else {
        const res = await api.createWord(this.word);
        this.flash('Word created!', 'success');
        this.$router.push(`/words/${res._id}`);
      }
    }
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');

.edit-word {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100%;
  padding: 3rem 1rem;
  background-color: #f8efff;
  font-family: 'Poppins', sans-serif;
  animation: fadeIn 1s ease;
}

.edit-form-container {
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

.ui.input input::placeholder {
  color: #b39ddb;
}

.actions {
  margin-top: 2rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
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
  border: none;
  cursor: pointer;
}

.btn-action:hover {
  background-color: #ab47bc;
  transform: scale(1.05);
}

.btn-action i {
  margin-right: 0.5rem;
}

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
