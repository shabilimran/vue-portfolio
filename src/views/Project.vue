<script setup lang="ts">
  import { ref } from 'vue'
  import ProjectCard from '../components/ProjectCard.vue'

  const hardcodeData = ref([
    {
      company: '2nd Company',
      companyBgColor: '#121212',
      companyColor: '#919191',
      project: 'CRM for something',
      stacks: 'angular, node',
    },
  ])
</script>

<template>
  <div class="flex flex-row gap-y-10 p-10 w-full justify-center flex-wrap">
    <div
      v-for="(expData, i) in hardcodeData"
      :key="i"
      class="flex justify-center md:w-1/2 w-full px-2"
    >
      <ProjectCard
        :company="expData.company"
        :company-bg-color="expData.companyBgColor"
        :company-color="expData.companyColor"
        :project="expData.project"
        :stacks="expData.stacks"
      />
    </div>
  </div>
</template>
