<script setup>
import { reactive, ref, computed } from 'vue'

const form = reactive({
  username: '',
  email: '',
  password: '',
  confirmPassword: ''
})

const errors = reactive({})
const loading = ref(false)
const success = ref(false)

// email regex
const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

function validateField(field) {
  errors[field] = ''

  if (field === 'username' && !form.username.trim()) {
    errors.username = 'Username required'
  }

  if (field === 'email') {
    if (!form.email.trim()) {
      errors.email = 'Email required'
    } else if (!emailPattern.test(form.email)) {
      errors.email = 'Invalid email'
    }
  }

  if (field === 'password') {
    if (!form.password) {
      errors.password = 'Password required'
    } else if (form.password.length < 6) {
      errors.password = 'Min 6 characters'
    }
  }

  if (field === 'confirmPassword') {
    if (!form.confirmPassword) {
      errors.confirmPassword = 'Confirm password required'
    } else if (form.confirmPassword !== form.password) {
      errors.confirmPassword = 'Passwords do not match'
    }
  }
}

// live validation
function onInput(field) {
  validateField(field)

  // confirm password dependency fix
  if (field === 'password' && form.confirmPassword) {
    validateField('confirmPassword')
  }
}

// final submit validation
function validateForm() {
  validateField('username')
  validateField('email')
  validateField('password')
  validateField('confirmPassword')

  return Object.keys(errors).every(key => !errors[key])
}

async function submitForm() {
  if (!validateForm()) return

  loading.value = true
  success.value = false

  // fake API delay
  setTimeout(() => {
    loading.value = false
    success.value = true

    // reset form
    form.username = ''
    form.email = ''
    form.password = ''
    form.confirmPassword = ''
  }, 1500)
}

// button control 
const isDisabled = computed(() => {
  return (
    loading.value ||
    !form.username ||
    !form.email ||
    !form.password ||
    !form.confirmPassword
  )
})
</script>

<template>
  {{isDisabled}}
  <div class="max-w-md mx-auto p-6 mt-10 bg-white shadow-lg rounded-lg">

    <h2 class="text-2xl font-bold mb-4 text-center">Register</h2>

    <p v-if="success" class="text-green-600 text-center mb-3">
      Form submitted successfully!
    </p>

    <form @submit.prevent="submitForm">

      <!-- Username -->
      <input
        v-model="form.username"
        @input="onInput('username')"
        placeholder="Username"
        class="w-full p-2 mb-1 border rounded"
        :class="errors.username ? 'border-red-500' : 'border-gray-300'"
      />
      <p class="text-red-500 text-sm mb-2">{{ errors.username }}</p>

      <!-- Email -->
      <input
        v-model="form.email"
        @input="onInput('email')"
        placeholder="Email"
        class="w-full p-2 mb-1 border rounded"
        :class="errors.email ? 'border-red-500' : 'border-gray-300'"
      />
      <p class="text-red-500 text-sm mb-2">{{ errors.email }}</p>

      <!-- Password -->
      <input
        v-model="form.password"
        type="password"
        @input="onInput('password')"
        placeholder="Password"
        class="w-full p-2 mb-1 border rounded"
        :class="errors.password ? 'border-red-500' : 'border-gray-300'"
      />
      <p class="text-red-500 text-sm mb-2">{{ errors.password }}</p>

      <!-- Confirm Password -->
      <input
        v-model="form.confirmPassword"
        type="password"
        @input="onInput('confirmPassword')"
        placeholder="Confirm Password"
        class="w-full p-2 mb-3 border rounded"
        :class="errors.confirmPassword ? 'border-red-500' : 'border-gray-300'"
      />
      <p class="text-red-500 text-sm mb-3">{{ errors.confirmPassword }}</p>

      <!-- Button -->
      <button
        type="submit"
        :disabled="isDisabled"
        class="w-full p-2 rounded text-white"
        :class="isDisabled ? 'bg-gray-400' : 'bg-blue-600 hover:bg-blue-700'"
      >
        {{ loading ? 'Submitting...' : 'Sign Up' }}
      </button>

    </form>
  </div>
</template>