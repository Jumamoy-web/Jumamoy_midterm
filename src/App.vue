<template>
  <div>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
      <div class="container-fluid">
        <router-link to="/" class="navbar-brand">BookApp</router-link>
        <div class="collapse navbar-collapse">
          <ul class="navbar-nav me-auto">
            <li class="nav-item">
              <router-link to="/" class="nav-link">Home</router-link>
            </li>
            <li class="nav-item">
              <router-link to="/about" class="nav-link">About</router-link>
            </li>
          </ul>
          <!-- Apply button on the right -->
          <button class="btn btn-success" @click="applyAction">Apply</button>
        </div>
      </div>
    </nav>

    <!-- Render current route -->
    <router-view />
  </div>
</template>
