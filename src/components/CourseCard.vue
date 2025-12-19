<script setup>
import { ref } from 'vue'
const courses = ref([
  {
    id: 1,
    title: 'Basics of Angular',
    category: 'Web',
    rating: 4.4,
    reviews: 8,
    duration: '17h 34m',
    progress: 65,
    description:
      'Introductory course for Angular and framework basics. Master Angular and build awesome apps.',
    image: 'https://cdn.vuetifyjs.com/images/cards/sunshine.jpg',
  },
  {
    id: 2,
    title: 'React for Beginners',
    category: 'Web',
    rating: 4.6,
    reviews: 12,
    duration: '14h 10m',
    progress: 30,
    description:
      'Learn React from scratch and build modern web applications.',
    image: 'https://cdn.vuetifyjs.com/images/cards/sunshine.jpg',
  },
  {
    id: 3,
    title: 'Vue.js Fundamentals',
    category: 'Web',
    rating: 4.8,
    reviews: 15,
    duration: '16h 20m',
    progress: 30,
    description:
      'Learn React from scratch and build modern web applications.',
    image: 'https://cdn.vuetifyjs.com/images/cards/sunshine.jpg',
  },
])
</script>

<template>
  <VContainer>
    <VRow>
      <VCol v-for="course in courses" :key="course.id" cols="12" sm="6" md="4">
  <VCard class="course-card" elevation="2" rounded="lg">
  <!-- Image -->
  <VImg
    :src="course.image"
    height="180"
    cover
    class="rounded-t-lg"
  />

  <VCardText class="pt-4">
    <!-- Top row -->
    <div class="d-flex align-center justify-space-between mb-2">
      <VChip
        size="small"
        variant="tonal"
        color="purple-lighten4"
      >
        {{ course.category }}
      </VChip>

      <div class="d-flex align-center gap-1 text-body-2">
        <span>{{ course.rating }}</span>
        <VIcon icon="tabler-star-filled" size="18" color="warning" />
        <span class="text-medium-emphasis">({{ course.reviews }})</span>
      </div>
    </div>

    <!-- Title -->
    <h5 class="text-h6 mb-1">
      {{ course.title }}
    </h5>

    <!-- Description -->
    <p class="text-body-2 text-medium-emphasis mb-4">
      {{ course.description }}
    </p>

    <!-- Duration -->
    <div class="d-flex align-center gap-2 mb-2 text-body-2">
      <VIcon icon="tabler-clock" size="18" />
      <span>{{ course.duration }}</span>
    </div>

    <!-- Progress -->
    <VProgressLinear
      :model-value="course.progress"
      height="6"
      rounded
      color="purple"
      class="mb-4"
    />

    <!-- Actions -->
    <VBtn
      block
      variant="outlined"
      class="mb-2"
      disabled
      color="purple"
    >
      Start Over
    </VBtn>
    <VBtn
      block
      color="purple"
      variant="flat"
    >
      Continue
      <VIcon end icon="tabler-arrow-right" />
    </VBtn>
  </VCardText>
</VCard>

      </VCol>
    </VRow>
  </VContainer>
</template>
