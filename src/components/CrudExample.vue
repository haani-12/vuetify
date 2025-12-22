<script setup>
import { ref, onMounted, computed } from 'vue'

const baseURL = 'https://jsonplaceholder.typicode.com'

const posts = ref([])
const loading = ref(false)
const error = ref('')

const form = ref({
  id: null,
  title: '',
  body: '',
})

const isEditing = ref(false)

const isFormValid = computed(() => {
  return form.value.title.trim() && form.value.body.trim()
})

const resetForm = () => {
  form.value = {
    id: null,
    title: '',
    body: '',
  }
  isEditing.value = false
}

// FETCH POSTS
const fetchPosts = async () => {
  loading.value = true
  error.value = ''
  try {
    const res = await fetch(`${baseURL}/posts?_limit=10`)
    if (!res.ok) throw new Error('Network response was not ok')
    posts.value = await res.json()
  } catch (err) {
    error.value = 'Failed to load posts'
  } finally {
    loading.value = false
  }
}

// CREATE POST
const createPost = async () => {
  if (!isFormValid.value) return

  loading.value = true
  error.value = ''
  try {
    const res = await fetch(`${baseURL}/posts`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        title: form.value.title,
        body: form.value.body,
        userId: 1,
      }),
    })
    if (!res.ok) throw new Error('Failed to create post')
    const data = await res.json()
    posts.value.unshift(data)
    resetForm()
  } catch (err) {
    error.value = 'Failed to create post'
  } finally {
    loading.value = false
  }
}


// START EDIT
const startEdit = (post) => {
  form.value = { ...post }
  isEditing.value = true
}

// UPDATE POST (PUT)
const updatePost = async () => {
  if (!form.value.id || !isFormValid.value) return

  loading.value = true
  error.value = ''
  try {
    // If ID > 100, JSONPlaceholder will 500. Handle locally for demo purposes.
    if (form.value.id > 10) {
      const data = { ...form.value, userId: 1 }
      const index = posts.value.findIndex(p => p.id === form.value.id)
      if (index !== -1) posts.value[index] = data
      resetForm()
      return 
    }

    const res = await fetch(`${baseURL}/posts/${form.value.id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        title: form.value.title,
        body: form.value.body,
        userId: 1,
      }),
    })
    if (!res.ok) throw new Error('Failed to update post')
    const data = await res.json()
    const index = posts.value.findIndex(p => p.id === form.value.id)
    if (index !== -1) posts.value[index] = data
    resetForm()
  } catch (err) {
    error.value = 'Failed to update post'
  } finally {
    loading.value = false
  }
}

// PATCH POST
const patchPost = async (post) => {
  loading.value = true
  error.value = ''
  try {
    const res = await fetch(`${baseURL}/posts/${post.id}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ title: post.title + ' (patched)' }),
    })
    if (!res.ok) throw new Error('Failed to patch post')
    const data = await res.json()
    const index = posts.value.findIndex(p => p.id === post.id)
    if (index !== -1) posts.value[index] = data
  } catch (err) {
    error.value = 'Failed to patch post'
  } finally {
    loading.value = false
  }
}

// DELETE POST
const deletePost = async (id) => {
  if (!confirm('Are you sure you want to delete this post?')) return

  loading.value = true
  error.value = ''
  try {
    const res = await fetch(`${baseURL}/posts/${id}`, { method: 'DELETE' })
    if (!res.ok) throw new Error('Failed to delete post')
    posts.value = posts.value.filter(p => p.id !== id)
  } catch (err) {
    error.value = 'Failed to delete post'
  } finally {
    loading.value = false
  }
}

onMounted(fetchPosts)
</script>


<template>
  <v-container class="py-10">
    <v-card elevation="8" rounded="xl">

      <!-- HEADER -->
      <v-card-title class="text-h5 font-weight-bold">
        Vuetify Axios CRUD Example
      </v-card-title>

      <v-card-text>

        <!-- ERROR -->
        <v-alert
          v-if="error"
          type="error"
          variant="tonal"
          class="mb-4"
        >
          {{ error }}
        </v-alert>

        <!-- LOADING -->
        <v-progress-linear
          v-if="loading"
          indeterminate
          color="primary"
          class="mb-4"
        />

        <!-- FORM -->
        <v-form @submit.prevent="isEditing ? updatePost() : createPost()">
          <v-row>
            <v-col cols="12">
              <v-text-field
                v-model="form.title"
                label="Name"
                variant="outlined"
                density="comfortable"
                required
              />
            </v-col>

            <v-col cols="12">
              <v-textarea
                v-model="form.body"
                label="Description"
                variant="outlined"
                rows="3"
                required
              />
            </v-col>

            <v-col cols="12" class="d-flex gap-3">
              <v-btn
                type="submit"
                color="primary"
                :loading="loading"
                :disabled="!isFormValid"
              >
                {{ isEditing ? 'Update (PUT)' : 'Create (POST)' }}
              </v-btn>

              <v-btn
                variant="outlined"
                @click="resetForm"
              >
                Reset
              </v-btn>
            </v-col>
          </v-row>
        </v-form>

        <!-- TABLE -->
        <v-data-table
          :headers="[
            { title: 'ID', key: 'id' },
            { title: 'Title', key: 'title' },
            { title: 'Body', key: 'body' },
            { title: 'Actions', key: 'actions' },
          ]"
          :items="posts"
          class="mt-6"
          item-key="id"
        >
          <template #item.actions="{ item }">
            <v-btn
              size="small"
              color="success"
              class="mr-2"
              @click="startEdit(item)"
            >
              Edit
            </v-btn>

            <v-btn
              size="small"
              color="info"
              class="mr-2"
              @click="patchPost(item)"
            >
              Patch
            </v-btn>

            <v-btn
              size="small"
              color="error"
              @click="deletePost(item.id)"
            >
              Delete
            </v-btn>
          </template>
        </v-data-table>

      </v-card-text>
    </v-card>
  </v-container>
</template>
