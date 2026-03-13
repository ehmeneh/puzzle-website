<!-- src/views/Home.vue -->
<template>
    <div class="home">
      <section class="hero">
        <h1 class="bubble-title">Welcome to Vocab App</h1>
        <p>Enhance your vocabulary with ease in multiple languages.</p>
        <router-link to="/words" class="cta">Start Learning</router-link>
      </section>
    </div>
  </template>
  
  <script>
  export default {
    name: 'Home'
  }
  </script>
  
  <style scoped>
  .home {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100%;
    padding: 3rem 1rem;
    background-color: #f8efff;
    animation: fadeIn 1s ease;
  }
  
  .hero {
    text-align: center;
    background-color: #e5d1f2;
    padding: 3rem;
    border-radius: 1.5rem;
    box-shadow: 0 10px 20px rgba(128, 0, 128, 0.1);
  }
  
  /* Bubble-style Title */
  .bubble-title {
    display: inline-block;
    background-color: #d1c4e9;
    color: #4a148c;
    padding: 1rem 2rem;
    border-radius: 3rem;
    box-shadow: 0 5px 15px rgba(80, 0, 120, 0.2);
    font-size: 2.5rem;
    font-weight: bold;
    margin-bottom: 1.5rem;
    animation: floatIn 0.8s ease-out;
  }
  
  .hero p {
    font-size: 1.2rem;
    color: #6a1b9a;
    margin-bottom: 2rem;
  }
  
  .cta {
    display: inline-block;
    padding: 0.75rem 1.5rem;
    background-color: #ba68c8;
    color: white;
    border-radius: 0.75rem;
    text-decoration: none;
    font-weight: bold;
    transition: background-color 0.3s ease;
  }
  
  .cta:hover {
    background-color: #ab47bc;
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
  