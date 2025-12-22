<script setup>
import { ref, onMounted, computed } from 'vue'
import axios from 'axios'

/* =======================
   AXIOS INSTANCE
======================= */
const api = axios.create({
  baseURL: 'https://jsonplaceholder.typicode.com',
})

/* =======================
   STATE
======================= */
const posts = ref([])
const loading = ref(false)
const error = ref('')

const form = ref({
  id: null,
  title: '',
  body: '',
})

const isEditing = ref(false)

/* =======================
   VALIDATION
======================= */
const isFormValid = computed(() => {
  return form.value.title.trim() && form.value.body.trim()
})

/* =======================
   RESET FORM
======================= */
const resetForm = () => {
  form.value = {
    id: null,
    title: '',
    body: '',
  }
  isEditing.value = false
}

/* =======================
   READ (GET)
======================= */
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

/* =======================
   CREATE (POST)
======================= */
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

/* =======================
   START EDIT
======================= */
const startEdit = (post) => {
  form.value = {
    id: post.id,
    title: post.title,
    body: post.body,
  }
  isEditing.value = true
}

/* =======================
   UPDATE (PUT)
======================= */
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

/* =======================
   PARTIAL UPDATE (PATCH)
======================= */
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

/* =======================
   DELETE
======================= */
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

/* =======================
   LOAD DATA
======================= */
onMounted(fetchPosts)
</script>

<template>
  <div class="min-h-screen bg-slate-100 py-10">
    <div class="max-w-5xl mx-auto px-4">
      <div class="bg-white border border-slate-200 shadow-xl rounded-2xl p-6">

        <!-- TITLE -->
        <h2 class="text-2xl font-semibold text-slate-800 mb-6">
          Vue 3 Axios CRUD (GET / POST / PUT / PATCH / DELETE)
        </h2>

        <!-- ERROR -->
        <div
          v-if="error"
          class="mb-4 rounded-lg bg-red-50 border border-red-200 px-4 py-2 text-sm text-red-700"
        >
          {{ error }}
        </div>

        <!-- LOADING -->
        <p v-if="loading" class="mb-4 text-sm text-slate-500">
          Loading...
        </p>

        <!-- FORM -->
        <form
          class="mb-8 grid gap-4"
          @submit.prevent="isEditing ? updatePost() : createPost()"
        >
          <input
            v-model="form.title"
            type="text"
            placeholder="Title"
            class="w-full rounded-lg border px-3 py-2"
          />

          <textarea
            v-model="form.body"
            rows="3"
            placeholder="Body"
            class="w-full rounded-lg border px-3 py-2 resize-none"
          />

          <div class="flex gap-3">
            <button
              type="submit"
              :disabled="loading || !isFormValid"
              class="rounded-lg bg-blue-600 px-4 py-2 text-white
                     disabled:opacity-50"
            >
              {{ isEditing ? 'Update (PUT)' : 'Create (POST)' }}
            </button>

            <button
              type="button"
              class="rounded-lg border px-4 py-2"
              @click="resetForm"
            >
              Reset
            </button>
          </div>
        </form>

        <!-- TABLE -->
        <div class="overflow-x-auto border rounded-xl">
          <table class="min-w-full divide-y">
            <thead class="bg-slate-50">
              <tr>
                <th class="px-4 py-3 text-left text-xs font-semibold">ID</th>
                <th class="px-4 py-3 text-left text-xs font-semibold">Title</th>
                <th class="px-4 py-3 text-left text-xs font-semibold">Actions</th>
              </tr>
            </thead>

            <tbody class="divide-y">
              <tr
                v-for="post in posts"
                :key="post.id"
                :class="post.id === form.id ? 'bg-blue-50' : ''"
              >
                <td class="px-4 py-2 text-sm">{{ post.id }}</td>
                <td class="px-4 py-2 text-sm">{{ post.title }}</td>
                <td class="px-4 py-2 text-sm flex gap-2">
                  <button
                    class="bg-emerald-600 text-white px-3 py-1 rounded"
                    @click="startEdit(post)"
                  >
                    Edit
                  </button>

                  <button
                    class="bg-indigo-600 text-white px-3 py-1 rounded"
                    @click="patchPost(post)"
                  >
                    Patch
                  </button>

                  <button
                    class="bg-rose-600 text-white px-3 py-1 rounded"
                    @click="deletePost(post.id)"
                  >
                    Delete
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

      </div>
    </div>
  </div>
</template>
