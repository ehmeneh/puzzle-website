<template>
  <div id="app">
    <header>
      <nav class="navbar">
        <div class="logo">Vocab App</div>
        <ul class="nav-links">
          <li><router-link to="/">Home</router-link></li>
          <li><router-link to="/words">Words</router-link></li>
          <li><router-link to="/words/new" class="item">Add Word</router-link></li>
          <li><router-link to="/test">Question&Answer</router-link></li>
        </ul>
      </nav>
    </header>

    <main class="main-content">
      <router-view></router-view>
    </main>

    <footer>
      <p>&copy; 2025 Vocab App. All rights reserved.</p>
    </footer>
  </div>
</template>

<script>
export default {
  name: "App"
};
</script>

<style scoped>
/* Reset */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body, html, #app {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* Navbar */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #D8BFD8; /* pastel purple */
  color: #fff;
  padding: 1rem 2rem;
}

.logo {
  font-size: 1.5rem;
  font-weight: bold;
  color: #4B0082; /* deep purple */
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 1.2rem;
}

.nav-links a {
  text-decoration: none;
  color: #fff;
  transition: color 0.3s ease;
  padding: 0.5rem 1rem;
  border-radius: 8px;
}

.nav-links a:hover {
  background-color: #E6D1F2; /* lighter pastel purple */
  color: #4B0082;
}

/* Main Content */
.main-content {
  flex: 1;
  padding: 2rem;
  background-color: #F8F0FA; /* very light purple background */
}

/* Footer */
footer {
  background: #D8BFD8;
  color: #4B0082;
  text-align: center;
  padding: 1rem;
  font-weight: 500;
}
</style>
