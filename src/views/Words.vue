<template>
    <div class="words">
      <section class="word-table">
        <h1 class="bubble-title">Dictionary</h1>
        <table id="words" class="ui celled compact table">
          <thead>
            <tr>
              <th>English</th>
              <th>Spanish</th>
              <th>German</th>
              <th colspan="3">Function</th>
            </tr>
          </thead>
          <tr v-for="(word, i) in words" :key="i">
            <td>{{ word.english }}</td>
            <td>{{ word.spanish }}</td>
            <td>{{ word.german }}</td>
            <td width="75" class="center aligned">
              <router-link :to="{ name: 'show', params: { id: word._id } }" class="btn-action" title="Show Details">
                <i class="fas fa-eye"></i> Show
              </router-link>
            </td>
            <td width="75" class="center aligned">
              <router-link :to="{ name: 'edit', params: { id: word._id } }" class="btn-action" title="Edit Word">
                <i class="fas fa-edit"></i> Edit
              </router-link>
            </td>
            <td width="75" class="center aligned" @click.prevent="onDestroy(word._id)">
              <a href="#" class="btn-action delete" title="Delete Word">
                <i class="fas fa-trash-alt"></i> Delete
              </a>
            </td>
          </tr>
        </table>
      </section>
    </div>
  </template>
  
  <script>
  import { api } from '../helpers/helpers';
  
  export default {
    name: 'words',
    data() {
      return {
        words: [],
      };
    },
    methods: {
      async onDestroy(id) {
        const sure = window.confirm('Are you sure you want to delete this word?');
        if (!sure) return;
        await api.deleteWord(id);
        this.flash('Word deleted!', 'success');
        const newWords = this.words.filter(word => word._id !== id);
        this.words = newWords;
      },
    },
    async mounted() {
      this.words = await api.getWords();
    },
  };
  </script>
  
  <style scoped>
  @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');
  
  .words {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100%;
    padding: 3rem 1rem;
    background-color: #f8efff;
    font-family: 'Poppins', sans-serif;
    animation: fadeIn 1s ease;
  }
  
  .word-table {
    text-align: center;
    background-color: #e5d1f2;
    padding: 3rem;
    border-radius: 1.5rem;
    box-shadow: 0 10px 20px rgba(128, 0, 128, 0.1);
    width: 100%;
    overflow-x: auto;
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
    margin-bottom: 1.5rem;
    animation: floatIn 0.8s ease-out;
    letter-spacing: 1px;
  }
  
  table {
    width: 100%;
    margin-top: 2rem;
    border-collapse: collapse;
    font-weight: 400;
    font-size: 1rem;
  }
  
  th, td {
    padding: 1rem;
    text-align: center;
    font-family: 'Poppins', sans-serif;
  }
  
  th {
    background-color: #ba68c8;
    color: white;
    font-weight: 600;
  }
  
  td {
    background-color: #fff;
  }
  
  td a {
    text-decoration: none;
    color: #6a1b9a;
    font-weight: 600;
  }
  
  .btn-action {
    padding: 0.75rem 1.5rem;
    background-color: #ba68c8;
    color: white;
    border-radius: 0.75rem;
    text-decoration: none;
    font-weight: 600;
    transition: all 0.3s ease;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 1rem;
  }
  
  .btn-action:hover {
    background-color: #ab47bc;
    transform: scale(1.05);
  }
  
  .btn-action i {
    margin-right: 0.5rem;
  }
  
  .btn-action.delete {
    background-color: #e57373;
  }
  
  .btn-action.delete:hover {
    background-color: #f44336;
  }
  
  td a:hover {
    cursor: pointer;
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
  