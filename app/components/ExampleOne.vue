<script setup lang="ts">
const showButton = ref(true)
</script>

<template>
  <h2 class="text-lg font-bold my-2">
    Example #1
  </h2>
  <p class="text-sm text-gray-500">
    The tooltip works normally, until you hide the button element and show it again.
    The tooltip will appear in the top left corner of the screen.
  </p>
  <div class="flex gap-2 my-2">
    <UTooltip text="What a wonderful tooltip!">
      <UButton v-if="showButton">
        Hover over me
      </UButton>
    </UTooltip>
    <UButton
      :label="showButton ? 'Hide button' : 'Show button'"
      variant="link"
      color="neutral"
      @click="showButton = !showButton"
    />
  </div>
</template>
