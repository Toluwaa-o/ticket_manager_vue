<template>
  <div class="min-h-screen bg-gray-50 flex items-center justify-center px-4 relative">
    <Toast
      v-if="toast"
      :message="toast.message"
      :type="toast.type"
      @close="() => (toast = null)"
    />

    <div class="absolute top-20 left-10 w-48 h-48 bg-indigo-200 rounded-full opacity-20"></div>
    <div class="absolute bottom-20 right-10 w-64 h-64 bg-purple-200 rounded-full opacity-20"></div>

    <div class="max-w-md w-full bg-white rounded-2xl shadow-xl p-8 relative z-10">
      <h2 class="text-3xl font-bold text-center mb-8 text-gray-800">Welcome Back</h2>

      <form @submit.prevent="handleSubmit" class="space-y-6">
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">Email</label>
          <input
            type="email"
            v-model="email"
            @input="errors.email = ''"
            class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent"
            placeholder="you@example.com"
          />
          <p v-if="errors.email" class="text-red-500 text-sm mt-1">{{ errors.email }}</p>
        </div>

        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">Password</label>
          <input
            type="password"
            v-model="password"
            @input="errors.password = ''"
            class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent"
            placeholder="••••••••"
          />
          <p v-if="errors.password" class="text-red-500 text-sm mt-1">{{ errors.password }}</p>
        </div>

        <button
          type="submit"
          class="w-full bg-indigo-600 text-white py-3 rounded-lg hover:bg-indigo-700 font-semibold"
        >
          Login
        </button>
      </form>

      <p class="text-center mt-6 text-gray-600">
        Don't have an account?
        <button
          @click="() => onNavigate('signup')"
          class="text-indigo-600 hover:underline font-medium"
        >
          Sign up
        </button>
      </p>

      <button
        @click="() => onNavigate('landing')"
        class="w-full mt-4 text-gray-600 hover:text-gray-800"
      >
        ← Back to home
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import Toast from "./Toast.vue";

const props = defineProps({
  onNavigate: Function,
  onLogin: Function,
});

const email = ref("");
const password = ref("");
const errors = ref({});
const toast = ref(null);

const validate = () => {
  const newErrors = {};
  if (!email.value) newErrors.email = "Email is required";
  if (!password.value) newErrors.password = "Password is required";
  return newErrors;
};

const handleSubmit = () => {
  const newErrors = validate();

  if (Object.keys(newErrors).length > 0) {
    errors.value = newErrors;
    return;
  }

  if (email.value && password.value) {
    const token = "mock_token_" + Date.now();
    localStorage.setItem("ticketapp_session", token);
    toast.value = { message: "Login successful!", type: "success" };
    setTimeout(() => props.onLogin(), 1000);
  } else {
    toast.value = { message: "Invalid credentials", type: "error" };
  }
};
</script>
