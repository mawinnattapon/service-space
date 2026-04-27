<script setup lang="ts">
definePageMeta({ layout: 'default' })

useSeoMeta({
  title: 'Service Space — Room 301',
  description: 'Universal Space Service Platform',
})

const activeModule = ref('home')
</script>

<template>
  <div class="page-shell">
    <TheNavbar v-model:activeModule="activeModule" />

    <main class="page-main" :style="{ paddingBottom: '80px' }">
      <HomeModule
        v-if="activeModule === 'home'"
        @navigate="activeModule = $event"
      />
      <OrderDiningModule v-else-if="activeModule === 'ordering'" />
      <ReportIssueModule v-else-if="activeModule === 'maintenance'" />
      <ServicesModule v-else-if="activeModule === 'services'" />
      <CheckoutQrModule v-else-if="activeModule === 'checkout'" />
    </main>
  </div>
</template>

<style scoped>
.page-shell {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--c-bg);
}

.page-main {
  flex: 1;
}
</style>
