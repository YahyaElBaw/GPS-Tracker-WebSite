<template>
  <div
    class="h-[100dvh] w-screen flex flex-col overflow-hidden"
    style="padding-top: env(safe-area-inset-top); padding-bottom: env(safe-area-inset-bottom); background-color: var(--bg-panel);"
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
