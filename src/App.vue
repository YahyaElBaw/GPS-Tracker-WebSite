<template>
  <div
    class="h-[100dvh] w-screen flex flex-col overflow-hidden pt-[max(env(safe-area-inset-top),12px)] md:pt-0 pb-[env(safe-area-inset-bottom)]"
    style="background-color: var(--bg-panel);"
  >
    <WindowTitleBar />
    <div class="flex-1 min-h-0 flex flex-col overflow-hidden">
      <RouterView />
    </div>
  </div>
</template>

<script setup lang="ts">
import { RouterView } from 'vue-router';
import WindowTitleBar from './components/WindowTitleBar.vue';
</script>
