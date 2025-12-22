<script setup>
import { ref, onMounted, computed } from 'vue'
import axios from 'axios'

const api = axios.create({
  baseURL: 'https://jsonplaceholder.typicode.com',
})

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

const fetchPosts = async () => {
  loading.value = true
  error.value = ''
  try {
    const res = await api.get('/posts?_limit=5')
    posts.value = res.data
  } catch (err) {
    error.value = 'Failed to load posts'
  } finally {
    loading.value = false
  }
}

const createPost = async () => {
  if (!isFormValid.value) return

  loading.value = true
  error.value = ''
  try {
    const res = await api.post('/posts', {
      title: form.value.title,
      body: form.value.body,
      userId: 1,
    })

    posts.value.unshift(res.data)
    resetForm()
  } catch (err) {
    error.value = 'Failed to create post'
  } finally {
    loading.value = false
  }
}

const startEdit = (post) => {
  form.value = {
    id: post.id,
    title: post.title,
    body: post.body,
  }
  isEditing.value = true
}


//Update
const updatePost = async () => {
  if (!form.value.id || !isFormValid.value) return

  loading.value = true
  error.value = ''
  try {
    const res = await api.put(`/posts/${form.value.id}`, {
      title: form.value.title,
      body: form.value.body,
      userId: 1,
    })

    const index = posts.value.findIndex(p => p.id === form.value.id)
    if (index !== -1) posts.value[index] = res.data

    resetForm()
  } catch (err) {
    error.value = 'Failed to update post'
  } finally {
    loading.value = false
  }
}


const patchPost = async (post) => {
  loading.value = true
  error.value = ''
  try {
    const res = await api.patch(`/posts/${post.id}`, {
      title: post.title + ' (patched)',
    })

    const index = posts.value.findIndex(p => p.id === post.id)
    if (index !== -1) posts.value[index] = res.data
  } catch (err) {
    error.value = 'Failed to patch post'
  } finally {
    loading.value = false
  }
}

 
//   DELETE

const deletePost = async (id) => {
  if (!confirm('Are you sure you want to delete this post?')) return

  loading.value = true
  error.value = ''
  try {
    await api.delete(`/posts/${id}`)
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
