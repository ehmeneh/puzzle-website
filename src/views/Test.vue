<template>
  <div class="test-page">
    <section class="test-form-container">
      <h1 class="bubble-title">Vocabulary Test</h1>

      <!-- Thông báo nếu chưa đủ từ -->
      <div v-if="words.length < 5" class="content-box warning-box">
        <p class="warning-text">⚠️ You need at least five words to begin the test.</p>
      </div>

      <!-- Thành phần test -->
      <div v-else class="content-box">
        <vocab-test :words="words" />
      </div>
    </section>
  </div>
</template>

<script>
import { api } from '../helpers/helpers';
import VocabTest from '../components/VocabTest.vue';

export default {
  name: 'test',
  components: {
    'vocab-test': VocabTest
  },
  data() {
    return {
      words: []
    };
  },
  async mounted() {
    this.words = await api.getWords();
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');

.test-page {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100%;
  padding: 3rem 1rem;
  background-color: #f8efff;
  font-family: 'Poppins', sans-serif;
  animation: fadeIn 1s ease;
}

.test-form-container {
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
  padding: 2rem;
  margin-bottom: 1.5rem;
  border-radius: 1rem;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.warning-box {
  border-left: 6px solid #ff9800;
  background-color: #fff3e0;
  color: #bf360c;
  font-size: 1.1rem;
  font-weight: 500;
  animation: shake 0.3s ease;
}

.warning-text {
  margin: 0;
  line-height: 1.6;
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

@keyframes shake {
  0%, 100% {
    transform: translateX(0);
  }
  20%, 60% {
    transform: translateX(-5px);
  }
  40%, 80% {
    transform: translateX(5px);
  }
}
</style>
