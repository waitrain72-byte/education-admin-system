<template>
  <div class="error-page">
    <div class="error-page__body">
      {{ $t('forbidden.message') }}
      <router-link class="error-page__link" to="/">{{ $t('common.backHome') }}</router-link>
    </div>
  </div>
</template>

<script setup>
// 无需额外逻辑，保持简洁
</script>

<style scoped>
.error-page {
  min-height: calc(100vh - 80px);
  min-height: calc(100dvh - 80px);
  padding: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.error-page__body {
  font-size: clamp(22px, 6vw, 40px);
  line-height: 1.5;
  overflow-wrap: anywhere;
}

.error-page__link {
  color: var(--xm-brand);
}
</style>
