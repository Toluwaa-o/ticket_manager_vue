<template>
  <div>
    <LandingPage
      v-if="currentPage === 'landing'"
      @navigate="handleNavigate"
    />

    <LoginPage
      v-if="currentPage === 'login'"
      @navigate="handleNavigate"
      @login="handleLogin"
    />

    <SignupPage
      v-if="currentPage === 'signup'"
      @navigate="handleNavigate"
    />

    <Dashboard
      v-if="currentPage === 'dashboard'"
      @navigate="handleNavigate"
      @logout="handleLogout"
    />

    <TicketManagement
      v-if="currentPage === 'tickets'"
      @navigate="handleNavigate"
      @logout="handleLogout"
    />
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import LandingPage from './components/LandingPage.vue'
import LoginPage from './components/Login.vue'
import SignupPage from './components/SignUp.vue'
import Dashboard from './components/Dashboard.vue'
import TicketManagement from './components/TicketManager.vue'

const currentPage = ref('landing')
const isAuthenticated = ref(false)

onMounted(() => {
  const session = localStorage.getItem('ticketapp_session')
  if (session) {
    isAuthenticated.value = true
    currentPage.value = 'dashboard'
  }
})

const handleLogin = () => {
  isAuthenticated.value = true
  currentPage.value = 'dashboard'
}

const handleLogout = () => {
  localStorage.removeItem('ticketapp_session')
  isAuthenticated.value = false
  currentPage.value = 'landing'
}

const handleNavigate = (page) => {
  if (['dashboard', 'tickets'].includes(page) && !isAuthenticated.value) {
    currentPage.value = 'login'
  } else {
    currentPage.value = page
  }
}

watch([currentPage, isAuthenticated], () => {
  if (['dashboard', 'tickets'].includes(currentPage.value) && !isAuthenticated.value) {
    currentPage.value = 'login'
  }
})
</script>

<style scoped>
@keyframes slide-in {
  from {
    transform: translateX(100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

.animate-slide-in {
  animation: slide-in 0.3s ease-out;
}
</style>
