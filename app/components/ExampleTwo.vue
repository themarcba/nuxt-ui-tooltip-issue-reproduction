<template>
  <h2 class="text-lg font-bold my-2">
    Example #2
  </h2>
  <p class="text-sm text-gray-500">
    The tooltip works normally at first. But after opening the drawer, then closing the drawer - the tooltip will appear unsolicitedly over the button.
  </p>
  <div class="flex gap-2 my-2">
    <UDrawer>
      <UTooltip text="What a wonderful tooltip!">
        <UButton label="Open drawer" />
      </UTooltip>

      <template #content>
        <Placeholder class="h-48 m-4" />
      </template>
    </UDrawer>
  </div>
</template>
