<template>
  <div class="min-h-screen flex flex-col md:flex-row">

    <!-- LEFT LOGIN FORM -->
    <div class="w-full md:w-1/3 bg-white flex items-center justify-center p-6">
      <div class="w-full max-w-sm">

        <h2 class="text-2xl font-semibold text-center mb-6">Login</h2>

        <div class="flex flex-col sm:flex-row gap-3 mb-4">
          <button type="button" class="flex-1 border rounded-lg py-2 flex items-center justify-center gap-2">
            <img src="/img/gugel.png" class="w-4">
            Google
          </button>

          <button type="button" class="flex-1 border rounded-lg py-2 flex items-center justify-center gap-2">
            <img src="/img/face.png" class="w-4">
            Facebook
          </button>
        </div>

        <div class="text-center text-gray-400 mb-4">Or</div>

        <form @submit.prevent="submit">

          <div class="mb-3">
            <label class="text-sm text-gray-900">Email Address</label>
            <input
              v-model="form.email"
              type="email"
              class="w-full border rounded-lg p-2 mt-1"
              placeholder="example@gmail.com"
            />
          </div>

          <div class="mb-3">
            <label class="text-sm text-gray-900">Password</label>
            <input
              v-model="form.password"
              type="password"
              class="w-full border rounded-lg p-2 mt-1"
              placeholder="********"
            />
          </div>

          <div class="flex justify-between text-sm mb-4">
            <label class="flex items-center gap-2">
              <input type="checkbox" v-model="form.remember">
              Remember me
            </label>

            <a href="/forgot-password" class="text-blue-500">
              Reset Password?
            </a>
          </div>

          <button
            type="submit"
            class="w-full bg-indigo-500 hover:bg-indigo-600 text-white py-2 rounded-lg"
            :disabled="form.processing"
          >
            Log in
          </button>

        </form>

        <p class="text-sm text-center mt-4">
          Don’t have account yet?
          <a href="/register" class="text-blue-500">New Account</a>
        </p>

      </div>
    </div>

    <!-- RIGHT ILLUSTRATION -->
    <div class="hidden md:flex md:w-2/3 bg-gray-100 items-center justify-center">
      <img src="/img/aemeath2.jpg" class="w-2/3 max-w-lg">
    </div>

  </div>
</template>
<script setup lang="ts">
import { useForm } from '@inertiajs/vue3'

const form = useForm({
  email: '',
  password: '',
  remember: false
})

function submit() {
  form.post('/login')
}
</script>