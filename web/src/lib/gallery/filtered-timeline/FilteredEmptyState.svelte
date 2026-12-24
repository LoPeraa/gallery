<script lang="ts">
  import { Button, Icon } from '@immich/ui';
  import { mdiImageOffOutline } from '@mdi/js';

  interface Props {
    /** What is missing, e.g. "No results". */
    message: string;
    /** Tells what to do about it. Left out when there is nothing to do. */
    description?: string;
    /** The button's label; the button shows only with `onClear`. */
    clearLabel?: string;
    onClear?: () => void;
  }

  let { message, description, clearLabel, onClear }: Props = $props();
</script>

<!-- Same icon and size as the search page's "No results". -->
<div
  class="flex min-h-[calc(66vh-11rem)] w-full place-content-center items-center px-4 dark:text-white"
  data-testid="empty-state-message"
>
  <div class="flex flex-col items-center text-center">
    <Icon icon={mdiImageOffOutline} size="3.5em" />
    <p class="mt-5 text-3xl font-medium">{message}</p>
    {#if description}
      <p class="mt-1 text-base font-normal">{description}</p>
    {/if}
    {#if onClear}
      <Button class="mt-6" shape="round" onclick={onClear} data-testid="empty-state-clear">{clearLabel}</Button>
    {/if}
  </div>
</div>
