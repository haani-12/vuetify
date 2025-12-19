<template>
  <v-container class="pa-6" max-width="500">
    <v-card elevation="3">
      <v-card-title class="text-h6">
        Select Project Dates
      </v-card-title>

      <v-card-text>
        <v-text-field
          label="Start Date"
          type="date"
          v-model="startDate"
        />

        <v-text-field
          label="End Date"
          type="date"
          v-model="endDate"
        />
      </v-card-text>

      <v-card-actions>
        <v-btn
        :disabled="loading"
        :loading="loading"
        class="text-none mb-4"
        color="indigo-darken-3"
        size="x-large"
        variant="flat"
        block
        @click="loading = !loading; sendDates();"
      >
        Verify and continue
      </v-btn>
      </v-card-actions>
    </v-card>
  </v-container>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

const startDate = ref('')
const endDate = ref('')

const sendDates = async () => {
  try {
    const response = await axios.post(
      'http://localhost:8000/api/project-dates',
      {
        start_date: startDate.value,
        end_date: endDate.value
      }
    )

    console.log('Backend Response:', response.data)
  } catch (error) {
    console.error('API Error:', error.response?.data || error.message)
  }
}
</script>
