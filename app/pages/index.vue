<script setup lang="ts">
definePageMeta({ layout: 'default' })

useSeoMeta({
  title: 'SPACE Luxury Resort',
  description: 'Universal Space Service Platform',
})

const activeModule = ref('home')
</script>

<template>
  <div class="shell">
    <TheNavbar v-model:activeModule="activeModule" />
    <main class="main">
      <HomeModule        v-if="activeModule === 'home'"        @navigate="activeModule = $event" />
      <OrderDiningModule v-else-if="activeModule === 'ordering'" />
      <ReportIssueModule v-else-if="activeModule === 'maintenance'" />
      <ServicesModule    v-else-if="activeModule === 'services'" />
      <CheckoutQrModule  v-else-if="activeModule === 'checkout'" />
    </main>
  </div>
</template>

<style scoped>
.shell {
  min-height: 100vh;
  background: var(--bg);
  display: flex;
  flex-direction: column;
}

.main {
  flex: 1;
  /* Reserve space for bottom nav on mobile */
  padding-bottom: 80px;
}

@media (min-width: 769px) {
  .main { padding-bottom: 0; }
}
</style>
