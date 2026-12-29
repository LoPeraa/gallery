<script lang="ts">
  import { globalSearchManager as manager } from '#lib/managers/global-search-manager.svelte.ts';
  import { getPhotosPersonFilterId, getPhotosPersonFilterThumbnailUrl } from '#lib/utils/photos-filter-options.ts';
  import type { FilterState } from '#lib/components/filter-panel/filter-panel.ts';
  import { Icon } from '@immich/ui';
  import { mdiCameraOutline, mdiMapMarkerOutline, mdiTagOutline } from '@mdi/js';
  import { Command } from 'bits-ui';

  type Row = { value: string; label: string; image?: string; icon?: string; apply: () => void };

  const query = $derived(manager.query.trim().toLowerCase());
  const add = (patch: (filters: FilterState) => Partial<FilterState>, names?: Parameters<typeof manager.addAlbumFilter>[1]) =>
    manager.addAlbumFilter((filters) => ({ ...filters, ...patch(filters) }), names);

  const groups = $derived.by(() => {
    const facets = manager.albumFacets;
    if (!facets) {
      return [];
    }
    const people: Row[] = facets.people.map((person) => {
      const id = getPhotosPersonFilterId(person);
      return {
        value: `album-person:${id}`,
        label: person.name,
        image: getPhotosPersonFilterThumbnailUrl(person),
        apply: () =>
          add((f) => ({ personIds: [...new Set([...f.personIds, id])] }), { personNames: new Map([[id, person.name]]) }),
      };
    });
    const places: Row[] = [
      ...facets.cities.map((city) => ({ value: `album-city:${city}`, label: city, icon: mdiMapMarkerOutline, apply: () => add(() => ({ city })) })),
      ...facets.countries.map((country) => ({ value: `album-country:${country}`, label: country, icon: mdiMapMarkerOutline, apply: () => add(() => ({ country })) })),
    ];
    const tags: Row[] = facets.tags.map((tag) => ({
      value: `album-tag:${tag.id}`,
      label: tag.value,
      icon: mdiTagOutline,
      apply: () => add((f) => ({ tagIds: [...new Set([...f.tagIds, tag.id])] }), { tagNames: new Map([[tag.id, tag.value]]) }),
    }));
    const cameras: Row[] = facets.cameraMakes.map((make) => ({ value: `album-camera:${make}`, label: make, icon: mdiCameraOutline, apply: () => add(() => ({ make })) }));
    return Object.entries({ People: people, Places: places, Tags: tags, Cameras: cameras })
      .map(([heading, rows]) => ({ heading, rows: rows.filter((row) => row.label && row.label.toLowerCase().includes(query)).slice(0, 5) }))
      .filter(({ rows }) => rows.length > 0);
  });
</script>

{#each groups as group (group.heading)}
  <Command.Group class="mb-4">
    <Command.GroupHeading class="px-3 pb-1 text-[11px] font-semibold tracking-wider text-gray-500 uppercase dark:text-gray-400">
      {group.heading}
    </Command.GroupHeading>
    <Command.GroupItems>
      {#each group.rows as row (row.value)}
        <Command.Item value={row.value} onSelect={row.apply} class="group">
          <div class="flex items-center gap-3 rounded-lg px-3 py-2 group-data-selected:bg-primary/10">
            {#if row.image}
              <img src={row.image} alt="" class="size-10 rounded-full object-cover" />
            {:else if row.icon}
              <span class="flex size-10 items-center justify-center rounded-lg bg-subtle"><Icon icon={row.icon} size="1.25em" /></span>
            {/if}
            <span class="truncate text-sm font-medium">{row.label}</span>
          </div>
        </Command.Item>
      {/each}
    </Command.GroupItems>
  </Command.Group>
{/each}
