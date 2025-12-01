<script setup lang="ts">
import { ref } from 'vue';

// Define the user data (same as before)
const users = ref([
    { id: 1, name: 'John Doe', email: 'john.d@example.com', status: 'Logged In' },
    { id: 2, name: 'Jane Smith', email: 'jane.s@example.com', status: 'Registered' },
    { id: 3, name: 'Alex Johnson', email: 'alex.j@example.com', status: 'Logged In' },
    { id: 4, name: 'Sarah Lee', email: 'sarah.l@example.com', status: 'Registered' },
]);
const headers = ['Name', 'Email', 'Status'];
</script>

<template>
  <div class="bg-gray-50 min-h-screen p-10">
    <h1 class="text-3xl font-light mb-8 text-gray-700">Dashboard</h1>

    <div class="bg-white border border-gray-200 rounded-lg overflow-hidden">
        
        <h2 class="text-lg font-medium p-4 border-b border-gray-200 text-gray-800">User Activity</h2>
        
        <table class="min-w-full divide-y divide-gray-200">
            
            <thead class="bg-white">
                <tr>
                    <th
                     v-for="header in headers"
                     :key="header"
                     class="px-6 py-3 text-left text-sm font-semibold text-gray-600 uppercase tracking-wider border-b border-gray-200"
                    >
                      {{ header }}
                    </th>
                </tr>
            </thead>

            <tbody class="bg-white divide-y divide-gray-100">
                <tr v-for="user in users" :key="user.id" class="hover:bg-gray-50 transition duration-100">
                    <td class="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">
                        {{ user.name }}
                    </td>
                    <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                        {{ user.email }}
                    </td>
                    <td class="px-6 py-4 whitespace-nowrap">
                        <span 
                            :class="{ 
                                // Simple status colors: focus on text color, minimal background
                                'text-green-700 bg-green-50': user.status === 'Logged In',
                                'text-blue-700 bg-blue-50': user.status === 'Registered',
                            }" 
                            class="px-3 py-1 inline-flex text-xs leading-5 font-medium rounded-full"
                        >
                            {{ user.status }}
                        </span>
                    </td>
                </tr>
            </tbody>

        </table>
    </div>

  </div>
</template>

<style scoped>
/* No custom CSS needed for this simple design */
</style>