<script lang="ts">
  import { globalSearchManager as manager } from '#lib/managers/global-search-manager.svelte.ts';
  import { getPhotosPersonFilterId, getPhotosPersonFilterThumbnailUrl } from '#lib/utils/photos-filter-options.ts';
  import type { FilterState } from '#lib/components/filter-panel/filter-panel.ts';
  import { Icon } from '@immich/ui';
  import { mdiCamera } from '@mdi/js';
  import { Command } from 'bits-ui';
  import { locale, t } from 'svelte-i18n';
  import { fade } from 'svelte/transition';
  import { localizeCountry } from '#lib/gallery/utils/country-names.ts';
  import PlaceRow from './rows/place-row.svelte';
  import TagRow from './rows/tag-row.svelte';

  type Row = { value: string; label: string; image?: string; kind: 'person' | 'place' | 'tag' | 'camera'; apply: () => void };

  const query = $derived(manager.query.trim().toLowerCase());
  const add = (patch: (filters: FilterState) => Partial<FilterState>, names?: Parameters<typeof manager.addAlbumFilter>[1]) =>
    manager.addAlbumFilter((filters) => ({ ...filters, ...patch(filters) }), names);

  const groups = $derived.by(() => {
    const facets = manager.albumFacets;
    if (!facets) {
      return [];
    }
    // Inside a space, people are that space's own, under their own ids.
    const spaceId = manager.albumScope?.kind === 'space' ? manager.albumScope.id : undefined;
    const people: Row[] = facets.people.map((person) => {
      const id = spaceId ? person.id : getPhotosPersonFilterId(person);
      return {
        value: `album-person:${id}`,
        label: person.name,
        kind: 'person',
        image: getPhotosPersonFilterThumbnailUrl(person, spaceId),
        apply: () =>
          add((f) => ({ personIds: [...new Set([...f.personIds, id])] }), { personNames: new Map([[id, person.name]]) }),
      };
    });
    const places: Row[] = [
      ...facets.cities.map((city) => ({ value: `album-city:${city}`, label: city, kind: 'place' as const, apply: () => add(() => ({ city })) })),
      ...facets.countries.map((country) => ({ value: `album-country:${country}`, label: localizeCountry(country, $locale), kind: 'place' as const, apply: () => add(() => ({ country })) })),
    ];
    const tags: Row[] = facets.tags.map((tag) => ({
      value: `album-tag:${tag.id}`,
      label: tag.value,
      kind: 'tag',
      apply: () => add((f) => ({ tagIds: [...new Set([...f.tagIds, tag.id])] }), { tagNames: new Map([[tag.id, tag.value]]) }),
    }));
    const cameras: Row[] = facets.cameraMakes.map((make) => ({ value: `album-camera:${make}`, label: make, kind: 'camera' as const, apply: () => add(() => ({ make })) }));
    const sections = [
      ['cmdk_people_heading', people],
      ['cmdk_places_heading', places],
      ['cmdk_tags_heading', tags],
      ['camera', cameras],
    ] as const;
    return sections
      .map(([heading, rows]) => ({ heading, rows: rows.filter((row) => row.label && row.label.toLowerCase().includes(query)).slice(0, 5) }))
      .filter(({ rows }) => rows.length > 0);
  });
</script>

{#each groups as group (group.heading)}
  <Command.Group class="mb-4">
    <Command.GroupHeading class="px-3 pb-1 text-[11px] font-semibold tracking-wider text-gray-500 uppercase dark:text-gray-400">
      {$t(group.heading)}
    </Command.GroupHeading>
    <Command.GroupItems>
      <div in:fade={{ duration: 120 }} out:fade={{ duration: 80 }}>
        {#each group.rows as row (row.value)}
          <Command.Item value={row.value} onSelect={row.apply} class="group">
            {#if row.kind === 'place'}
              <PlaceRow item={{ name: row.label } as never} />
            {:else if row.kind === 'tag'}
              <TagRow item={{ name: row.label, value: row.label } as never} />
            {:else}
              <div class="flex h-[52px] items-center gap-3 rounded-lg px-3 py-2 transition-colors duration-80 ease-out group-data-selected:bg-primary/10">
                {#if row.kind === 'person'}
                  <img src={row.image} alt="" class="size-10 rounded-full object-cover" loading="lazy" />
                {:else}
                  <div class="flex size-8 items-center justify-center rounded-md bg-subtle/40">
                    <Icon icon={mdiCamera} size="1.125em" class="text-gray-500 dark:text-gray-400" />
                  </div>
                {/if}
                <div class="min-w-0 flex-1 truncate text-sm font-medium">{row.label}</div>
              </div>
            {/if}
          </Command.Item>
        {/each}
      </div>
    </Command.GroupItems>
  </Command.Group>
{/each}
