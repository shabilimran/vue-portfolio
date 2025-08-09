<template>
  <div class="relative group w-full max-w-md">
    <div
      class="flex flex-col justify-center text-center gap-y-2 p-6 border-2 border-border text-white rounded-2xl"
    >
      <div
        class="text-sm w-fit px-4 py-px rounded-full"
        :style="{ backgroundColor: companyBgColor, color: companyColor }"
      >
        {{ company }}
      </div>
      <p class="text-2xl">{{ project }}</p>
      <p class="text-base">{{ stacks }}</p>
    </div>
  </div>
</template>

<script lang="ts" setup>
  const props = defineProps<{
    company: string
    companyColor: string
    companyBgColor: string
    project: string
    stacks: string
  }>()
</script>

<style scoped></style>
