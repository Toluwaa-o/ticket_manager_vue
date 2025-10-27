<template>
  <div class="min-h-screen bg-gray-50 flex items-center justify-center px-4">
    <Toast
      v-if="toast"
      :message="toast.message"
      :type="toast.type"
      @close="toast = null"
    />
    <div class="max-w-md w-full bg-white rounded-2xl shadow-xl p-8">
      <h2 class="text-3xl font-bold text-center mb-8 text-gray-800">
        Create Account
      </h2>

      <form @submit.prevent="handleSubmit" class="space-y-6">
        <!-- Full Name -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Full Name
          </label>
          <input
            type="text"
            v-model="formData.name"
            @input="errors.name = ''"
            class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent"
          />
          <p v-if="errors.name" class="text-red-500 text-sm mt-1">
            {{ errors.name }}
          </p>
        </div>

        <!-- Email -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Email
          </label>
          <input
            type="email"
            v-model="formData.email"
            @input="errors.email = ''"
            class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent"
          />
          <p v-if="errors.email" class="text-red-500 text-sm mt-1">
            {{ errors.email }}
          </p>
        </div>

        <!-- Password -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Password
          </label>
          <input
            type="password"
            v-model="formData.password"
            @input="errors.password = ''"
            class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent"
          />
          <p v-if="errors.password" class="text-red-500 text-sm mt-1">
            {{ errors.password }}
          </p>
        </div>

        <!-- Confirm Password -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Confirm Password
          </label>
          <input
            type="password"
            v-model="formData.confirmPassword"
            @input="errors.confirmPassword = ''"
            class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent"
          />
          <p v-if="errors.confirmPassword" class="text-red-500 text-sm mt-1">
            {{ errors.confirmPassword }}
          </p>
        </div>

        <!-- Submit -->
        <button
          type="submit"
          class="w-full bg-indigo-600 text-white py-3 rounded-lg hover:bg-indigo-700 font-semibold"
        >
          Sign Up
        </button>
      </form>

      <p class="text-center mt-6 text-gray-600">
        Already have an account?
        <button
          @click="onNavigate('login')"
          class="text-indigo-600 hover:underline font-medium"
        >
          Login
        </button>
      </p>

      <button
        @click="onNavigate('landing')"
        class="w-full mt-4 text-gray-600 hover:text-gray-800"
      >
        ← Back to home
      </button>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'
import Toast from './Toast.vue'

// Props
defineProps({
  onNavigate: {
    type: Function,
    required: true
  }
})

// State
const formData = reactive({
  name: '',
  email: '',
  password: '',
  confirmPassword: ''
})

const errors = reactive({})
const toast = ref(null)

// Validation
const validate = () => {
  const newErrors = {}
  if (!formData.name) newErrors.name = 'Name is required'
  if (!formData.email) newErrors.email = 'Email is required'
  if (!formData.password) newErrors.password = 'Password is required'
  if (formData.password !== formData.confirmPassword) {
    newErrors.confirmPassword = 'Passwords do not match'
  }
  return newErrors
}

// Submit Handler
const handleSubmit = () => {
  const newErrors = validate()
  if (Object.keys(newErrors).length > 0) {
    Object.assign(errors, newErrors)
    return
  }

  toast.value = { message: 'Account created successfully!', type: 'success' }
  setTimeout(() => onNavigate('login'), 1500)
}
</script>
