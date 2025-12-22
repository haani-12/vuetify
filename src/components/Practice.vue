<script setup>
    import {ref, computed, watch} from 'vue'

    const msg = ref(0)

    const a = ref(0)
    const b = ref(0)
    const comMsg = computed(()=>{
        return Number(a.value) + Number(b.value);
    })
    watch(a, (newVal, oldVal) => {
msg.value = Number(newVal) + 1 + Number(b.value);
    })
</script>
<template>
<h1>Wacth: {{ msg }}</h1>
<input v-model="a">
<input v-model="b">
<h1>Computed: {{ comMsg }}</h1>
</template>