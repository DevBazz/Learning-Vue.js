  
  <script setup>
  import { ref } from 'vue';

  const props = defineProps({
    username: { type: String, required: true }
  })

 const user = ref()

  const fetchData = ()=> {
      fetch(`https://api.github.com/users/${props.username}`)
      .then( async (res) => { 
        const data = await res.json()
        user.value = data 
    })
      
  }

  fetchData()
  </script>
  
  

<template>
    <div v-if="user" class="card">
      <img class="avatar" :src="user.avatar_url" alt="User Avatar" />
      <h2 class="username">{{ user.name }}</h2>
      <p class="bio">A mysterious creature who loves open source 🐱‍👤</p>
      <div class="stats">
        <div>
          <strong>{{user.public_repos}}</strong>
          <span>Repos</span>
        </div>
        <div>
          <strong>{{user.followers}}</strong>
          <span>Followers</span>
        </div>
        <div>
          <strong>{{ user.following }}</strong>
          <span>Following</span>
        </div>
      </div>
      <a :href="user.html_url" target="_blank" class="btn">View Profile</a>
    </div>
  </template>


  <style scoped>
  .card {
    width: 300px;
    padding: 20px;
    border-radius: 12px;
    background: #fff;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    text-align: center;
    font-family: Arial, sans-serif;
    transition: transform 0.2s ease;
  }
  
  .card:hover {
    transform: translateY(-5px);
  }
  
  .avatar {
    width: 90px;
    height: 90px;
    border-radius: 50%;
    margin-bottom: 15px;
  }
  
  .username {
    margin: 8px 0;
    font-size: 1.4rem;
    font-weight: bold;
    color: #24292f;
  }
  
  .bio {
    font-size: 0.9rem;
    color: #57606a;
    margin-bottom: 15px;
  }
  
  .stats {
    display: flex;
    justify-content: space-around;
    margin-bottom: 15px;
  }
  
  .stats div {
    text-align: center;
  }
  
  .stats strong {
    display: block;
    font-size: 1.1rem;
    color: #24292f;
  }
  
  .stats span {
    font-size: 0.8rem;
    color: #57606a;
  }
  
  .btn {
    display: inline-block;
    text-decoration: none;
    padding: 8px 16px;
    border-radius: 8px;
    background-color: #24292f;
    color: white;
    font-size: 0.9rem;
    transition: background 0.2s ease;
  }
  
  .btn:hover {
    background-color: #444d56;
  }
  </style>
  