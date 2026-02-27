<script setup lang="ts">
import { supabase } from '@/lib/supabaseClient'
import { ref } from 'vue'
import type { Tables } from '../../../database/types'

const projects = ref<Tables<'projects'>[] | null>(null)

;(async () => {
    const { data, error } = await supabase.from('projects').select()
    if (error) {
      console.error('Error fetching projects:', error)
    }

    projects.value = data

    console.log('Projects:', projects)
  })()
</script>

<template>
  <div>
    <h1>Projects Page</h1>
    <RouterLink to="/">Home Page</RouterLink>
    <ul>
      <li v-for="project in projects" :key="project.id">
        {{ project.name }}
        <RouterLink :to="{ name: '/projects/[id]', params: { id: project.slug } }">View Project</RouterLink>
      </li>
    </ul>
  </div>
</template>