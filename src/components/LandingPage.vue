<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Navigation -->
    <nav class="bg-white shadow-sm">
      <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16">
          <div class="text-2xl font-bold text-indigo-600">TicketFlow</div>

          <!-- Desktop Menu -->
          <div class="hidden md:flex gap-4">
            <button
              @click="() => onNavigate('login')"
              class="px-6 py-2 text-indigo-600 hover:text-indigo-700 font-medium"
            >
              Login
            </button>
            <button
              @click="() => onNavigate('signup')"
              class="px-6 py-2 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 font-medium"
            >
              Get Started
            </button>
          </div>

          <!-- Mobile Menu Button -->
          <button title="menu" class="md:hidden" @click="toggleMobileMenu">
            <MenuIcon class="w-6 h-6" />
          </button>
        </div>

        <!-- Mobile Menu -->
        <div v-if="mobileMenuOpen" class="md:hidden pb-4 space-y-2">
          <button
            @click="() => onNavigate('login')"
            class="block w-full text-left px-4 py-2 text-indigo-600 hover:bg-gray-50"
          >
            Login
          </button>
          <button
            @click="() => onNavigate('signup')"
            class="block w-full text-left px-4 py-2 text-indigo-600 hover:bg-gray-50"
          >
            Get Started
          </button>
        </div>
      </div>
    </nav>

    <!-- Hero Section -->
    <div class="relative bg-gradient-to-br from-indigo-600 to-purple-700 text-white overflow-hidden">
      <div class="absolute top-10 right-10 w-64 h-64 bg-white opacity-10 rounded-full"></div>
      <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8 py-20 md:py-32 relative z-10">
        <div class="text-center max-w-3xl mx-auto">
          <h1 class="text-4xl md:text-6xl font-bold mb-6">
            Manage Tickets Effortlessly
          </h1>
          <p class="text-xl md:text-2xl mb-8 text-indigo-100">
            Streamline your support workflow with our powerful ticket management system
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <button
              @click="() => onNavigate('signup')"
              class="px-8 py-4 bg-white text-indigo-600 rounded-lg hover:bg-gray-100 font-semibold text-lg"
            >
              Get Started Free
            </button>
            <button
              @click="() => onNavigate('login')"
              class="px-8 py-4 bg-indigo-500 text-white rounded-lg hover:bg-indigo-400 font-semibold text-lg border-2 border-white"
            >
              Login
            </button>
          </div>
        </div>
      </div>
      <svg class="absolute bottom-0 w-full" viewBox="0 0 1440 120" preserveAspectRatio="none">
        <path
          fill="#f9fafb"
          d="M0,64 C240,96 480,112 720,96 C960,80 1200,48 1440,64 L1440,120 L0,120 Z"
        />
      </svg>
    </div>

    <!-- Features Section -->
    <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8 py-20">
      <h2 class="text-3xl md:text-4xl font-bold text-center mb-12 text-gray-800">
        Why Choose TicketFlow?
      </h2>
      <div class="grid md:grid-cols-3 gap-8">
        <div class="bg-white p-8 rounded-2xl shadow-lg hover:shadow-xl transition-shadow">
          <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mb-4">
            <CheckCircleIcon class="text-green-600 w-8 h-8" />
          </div>
          <h3 class="text-xl font-bold mb-3 text-gray-800">Easy Ticket Creation</h3>
          <p class="text-gray-600">
            Create and assign tickets in seconds with our intuitive interface
          </p>
        </div>

        <div class="bg-white p-8 rounded-2xl shadow-lg hover:shadow-xl transition-shadow">
          <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mb-4">
            <Edit2Icon class="text-blue-600 w-8 h-8" />
          </div>
          <h3 class="text-xl font-bold mb-3 text-gray-800">Real-time Updates</h3>
          <p class="text-gray-600">
            Track ticket status and updates in real-time across your team
          </p>
        </div>

        <div class="bg-white p-8 rounded-2xl shadow-lg hover:shadow-xl transition-shadow">
          <div class="w-16 h-16 bg-purple-100 rounded-full flex items-center justify-center mb-4">
            <SaveIcon class="text-purple-600 w-8 h-8" />
          </div>
          <h3 class="text-xl font-bold mb-3 text-gray-800">Organized Workflow</h3>
          <p class="text-gray-600">
            Keep your support workflow organized and efficient
          </p>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-8">
      <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <p class="text-gray-400">© 2025 TicketFlow. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { CheckCircle as CheckCircleIcon, Menu as MenuIcon, Edit2 as Edit2Icon, Save as SaveIcon } from "lucide-vue-next";

const props = defineProps({
  onNavigate: Function,
});

const mobileMenuOpen = ref(false);
const toggleMobileMenu = () => (mobileMenuOpen.value = !mobileMenuOpen.value);
</script>
