<script setup lang="ts">
/** The CrowdPlay mark, two eyes and a smile, plus the wordmark. */
withDefaults(defineProps<{ size?: number; word?: boolean }>(), { size: 42, word: true })
</script>

<template>
  <span class="dlogo">
    <span v-if="word" class="word">crowdPlay</span>
    <span class="sr-only">CrowdPlay</span>
  </span>
</template>

<style scoped>
.dlogo {
  display: inline-flex;
  align-items: center;
  gap: 11px;
}
.word {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 30px;
  letter-spacing: -0.03em;
  color: var(--ink);
}
</style>
