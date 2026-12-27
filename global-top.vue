<template>
  <!-- Slide number, bottom right; hidden on the title slide -->
  <div v-if="$nav.currentLayout !== 'cover' && $page > 1" class="slide-no">
    <SlideCurrentNo /> / <SlidesTotal />
  </div>
</template>

<style scoped>
.slide-no {
  position: absolute;
  right: 12px;
  bottom: 5px;
  font-size: 11px;
  color: var(--muted);
}
</style>
