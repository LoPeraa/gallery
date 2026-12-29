<script lang="ts">
  import { localizeCountry } from '#lib/gallery/utils/country-names.ts';
  import { globalSearchManager as manager } from '#lib/managers/global-search-manager.svelte.ts';
  import { getPhotosPersonFilterId, getPhotosPersonFilterThumbnailUrl } from '#lib/utils/photos-filter-options.ts';
  import { Button, Icon } from '@immich/ui';
  import { mdiCamera, mdiMapMarker, mdiTag } from '@mdi/js';
  import { locale, t } from 'svelte-i18n';

  interface Props {
    /** The selected command value, e.g. `album-person:<id>`. */
    value: string;
  }
  let { value }: Props = $props();

  const item = $derived.by(() => {
    const split = value.indexOf(':');
    const kind = value.slice(0, split);
    const id = value.slice(split + 1);
    const facets = manager.albumFacets;
    if (!facets || !kind.startsWith('album-')) {
      return;
    }
    if (kind === 'album-person') {
      const spaceId = manager.albumScope?.kind === 'space' ? manager.albumScope.id : undefined;
      const person = facets.people.find((p) => (spaceId ? p.id : getPhotosPersonFilterId(p)) === id);
      return person && { label: person.name, image: getPhotosPersonFilterThumbnailUrl(person, spaceId), icon: undefined };
    }
    if (kind === 'album-tag') {
      return { label: facets.tags.find((tag) => tag.id === id)?.value ?? '', image: undefined, icon: mdiTag };
    }
    const label = kind === 'album-country' ? localizeCountry(id, $locale) : id;
    return { label, image: undefined, icon: kind === 'album-camera' ? mdiCamera : mdiMapMarker };
  });

  // Same action as the row itself.
  const apply = () => document.querySelector<HTMLElement>(`[data-command-item][data-value="${CSS.escape(value)}"]`)?.click();
</script>

{#if item}
  <div class="flex h-full flex-col items-center justify-center gap-3 px-6 text-center">
    {#if item.image}
      <img src={item.image} alt="" class="size-36 rounded-full object-cover" />
    {:else if item.icon}
      <Icon icon={item.icon} size="64" class="text-gray-400" />
    {/if}
    <p class="text-lg font-semibold">{item.label}</p>
    <Button shape="round" size="small" onclick={apply}>
      {item.image ? $t('cmdk_album_preview_person') : $t('cmdk_album_preview_photos')}
    </Button>
  </div>
{/if}
