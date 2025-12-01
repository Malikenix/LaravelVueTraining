<script setup>
const message = "Welcome to Home Page"
</script>
<template>
    <h2 class="flex justify-center center">{{ message }}</h2>
    <Link
      class="ml-10 bg-red-900 rounded-md px-4 py-1.5"
        >Go to Dashboard
    </Link>
</template>