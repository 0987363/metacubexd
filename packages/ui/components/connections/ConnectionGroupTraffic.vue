<script setup lang="ts">
import type { ConnectionTraffic } from '~/utils/connectionCells'
import { formatBytes } from '~/utils'

defineProps<{ totals: ConnectionTraffic }>()
const { t } = useI18n()
</script>

<template>
  <span
    class="conn-group-traffic ms-auto grid w-[18em] max-w-full grid-cols-2 gap-x-2 text-xs whitespace-nowrap text-base-content tabular-nums max-md:basis-full"
    dir="ltr"
  >
    <span :title="t('dlSpeed')"
      >↓ {{ formatBytes(totals.downloadSpeed) }}/s</span
    >
    <span :title="t('ulSpeed')">↑ {{ formatBytes(totals.uploadSpeed) }}/s</span>
    <span class="text-base-content/70" :title="t('dl')"
      >∑ ↓{{ formatBytes(totals.download) }}</span
    >
    <span class="text-base-content/70" :title="t('ul')"
      >∑ ↑{{ formatBytes(totals.upload) }}</span
    >
  </span>
</template>
